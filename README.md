# wow-lakehouse

Pipeline de dados em arquitetura medalhão (landing → bronze → silver → gold) no **Databricks**, construído sobre a API pública da **Raider.IO** para analisar as melhores corridas de **Mítica+ de World of Warcraft**.

Projeto final da trilha Engenheiro de Dados Pleno.

---

## A pergunta de negócio

> Nas 100 melhores corridas de Mítica+ de cada dungeon da temporada, **quais dungeons chegam às chaves mais altas** e **quais especializações dominam os grupos** em cada região (EUA e Europa)?

---

## Fonte dos dados

- **API:** [Raider.IO API v1](https://raider.io/api), pública e **sem chave de acesso**.
- **Endpoints usados:**
  - `mythic-plus/static-data`: lista as temporadas e as dungeons de cada uma (expansão Midnight, `expansion_id = 11`).
  - `mythic-plus/runs`: ranking de corridas, 20 por página, filtrado por temporada, região e dungeon.
- **Recorte:** temporada `season-mn-2`, regiões `us` e `eu`, 8 dungeons, top 100 corridas por dungeon (5 páginas).

Como a API não exige chave, **nenhum segredo é usado nem guardado** neste repositório. A autenticação no Databricks fica no perfil local da CLI (`~/.databrickscfg`), fora do código.

---

## Arquitetura

```
Raider.IO API
     │  01_extracao  (por região, conferida contra a API)
     ▼
landing/runs/regiao=us|eu/temporada=.../dungeon=.../pagina=NN.json
     │  02_bronze    (Auto Loader + checkpoint, por região)
     ▼
bronze.runs_us_raw, bronze.runs_eu_raw     (1 linha por página, como veio da API)
     │  03_silver    (explode, tipos, data quality, MERGE)
     ▼
silver.corridas         (1 linha por corrida)
silver.participantes    (1 linha por vaga do grupo, 5 por corrida)
     │  04_gold      (SQL, recriada a cada execução)
     ▼
gold.dungeons_por_regiao
gold.especializacoes_por_regiao
```

Tudo fica no catálogo do Unity Catalog `wow_lakehouse`, com os schemas `bronze`, `silver` e `gold` e os volumes `bronze.landing` e `bronze.checkpoints`.

---

## Estrutura do repositório

```
wow-lakehouse/
├── databricks.yml          # Job do pipeline (Databricks Asset Bundle)
├── README.md
└── notebooks/
    ├── 00_setup.ipynb      # catálogo, schemas e volumes
    ├── 01_extracao.ipynb   # API → landing
    ├── 02_bronze.ipynb     # landing → bronze
    ├── 03_silver.ipynb     # bronze → silver
    └── 04_gold.ipynb       # silver → gold (SQL)
```

Cada célula dos notebooks começa com um cabeçalho que diz a sua ordem e a sua função.

---

## Camadas em detalhe

### Landing: `01_extracao`

- Busca na própria API a lista de dungeons da temporada (nada fica fixo no código).
- Para cada dungeon, baixa 5 páginas e só salva se passar em **três conferências contra a API**:
  1. **Quantidade:** exatamente 100 corridas.
  2. **Posições sem buraco:** as posições são exatamente 1 a 100.
  3. **IDs distintos:** 100 `keystone_run_id` diferentes. Protege contra o ranking mudar no meio da paginação e uma corrida aparecer em duas páginas.
- Os arquivos são salvos **byte a byte**, como vieram da API, com **nome fixo** (`pagina=00.json` a `pagina=04.json`). Rodar de novo sobrescreve, sem duplicar: a extração é **idempotente**.
- Erros 429 e 5xx são repetidos com espera exponencial (1, 2, 4, 8 e 16 s). Erros 4xx param na hora.
- Uma conferência final exige uma pasta por dungeon da API, com 5 arquivos cada.

### Bronze: `02_bronze`

- **Auto Loader** (`cloudFiles`) com **checkpoint próprio por região**: só lê arquivos novos.
- `trigger(availableNow=True)`: processa o que existe e desliga, como um lote.
- Guarda cada página exatamente como veio, com duas colunas de auditoria: `_ingested_at` e `_source_file`. As pastas `temporada=` e `dungeon=` viram colunas.
- **Conferência:** o número de linhas tem que ser igual ao número de arquivos da landing, e a soma das corridas tem que ser 20 por página.

| Tabela | Linhas | Corridas |
|---|---|---|
| `bronze.runs_us_raw` | 40 | 800 |
| `bronze.runs_eu_raw` | 40 | 800 |

### Silver: `03_silver`

Duas tabelas com **schema explícito** no `CREATE TABLE`, **comentário em cada coluna**, chaves declaradas e `GRANT SELECT` para `account users` (princípio do menor privilégio).

| Tabela | Grão | Chave primária | Linhas |
|---|---|---|---|
| `silver.corridas` | 1 por corrida | `corrida_id` | 1.600 (800 por região) |
| `silver.participantes` | 1 por vaga do grupo | `(corrida_id, vaga)` | 8.000 (4.000 por região) |

`participantes.corrida_id` tem **chave estrangeira** para `corridas`.

**Escopo:** entram todas as corridas do top 100 de cada dungeon e todos os 5 jogadores de cada corrida, inclusive os anônimos (100 vagas na Europa, 0 nos EUA). Campos que não respondem a pergunta (vídeos, facção, talentos, dados do reino) ficam só na Bronze.

**Gravação:** `MERGE`, idempotente.
- Corridas: insere as novas e só atualiza as que mudaram de posição ou de pontuação no ranking.
- Participantes: só insere, porque os dados de um jogador numa corrida passada não mudam.

**Data quality** (se qualquer regra falhar, nada é gravado):

| Regra | Corridas | Participantes |
|---|---|---|
| Chave primária não nula | ✔ | ✔ |
| Chave primária sem repetição | ✔ | ✔ |
| Região conhecida (`us` ou `eu`) | ✔ | ✔ |
| Nível da chave entre 2 e 40 | ✔ | |
| Posição entre 1 e 100 | ✔ | |
| Tempo maior que zero | ✔ | |
| Função conhecida (`tank`, `healer`, `dps`) | | ✔ |
| Vaga entre 0 e 4 | | ✔ |
| Exatamente 5 jogadores por corrida | | ✔ |

A lógica comum (remover duplicatas, conferir qualidade, gravar com MERGE) está em três funções reutilizáveis, escritas uma vez só.

### Gold: `04_gold` (SQL)

Recriadas do zero a cada execução com `CREATE OR REPLACE TABLE ... AS SELECT`, com comentário na tabela e em cada coluna.

| Tabela | Grão | Responde |
|---|---|---|
| `gold.dungeons_por_regiao` | dungeon × região | Quais dungeons chegam às chaves mais altas? Nível máximo e médio, % no tempo e tempo médio. |
| `gold.especializacoes_por_regiao` | especialização × região | Quais especializações dominam? Vagas, corridas, % das corridas e ranking dentro da função. |

As duas regiões ficam **lado a lado, nunca somadas**. **Conferência:** por região, cada Gold soma o mesmo que a Silver (800 corridas e 4.000 vagas). Se não bater, a execução para com `raise_error`.

---

## Decisões e descobertas

**1. Jogadores anônimos e a troca da chave.**
A primeira chave de `participantes` era `(corrida_id, personagem_id)`. A regra de data quality "5 jogadores por corrida" barrou 27 corridas na Europa. A investigação mostrou que a Raider.IO envia jogadores anônimos (nomes `Anon...`) **todos com `personagem_id = 0`**: quando dois caíam no mesmo grupo, a deduplicação apagava um deles. A chave passou a ser `(corrida_id, vaga)`, os anônimos ficaram com `personagem_id` nulo e ganharam a coluna `anonimo`. Nenhum jogador é perdido, e as classes deles continuam contando na análise.

**2. O MERGE e os valores nulos.**
Com `personagem_id` nulo, um `ON ... personagem_id = ...` nunca encontraria os anônimos (nulo não é igual a nulo) e os inseriria de novo a cada execução. Por isso o `ON` usa `vaga`, que nunca é nula.

**3. Normalização da região.**
Um teste com o widget em `US` gravou a região em maiúsculas, o que dividiria os EUA em dois grupos na Gold. Todos os parâmetros passaram a ser normalizados com `.strip().lower()`, e entrou a regra de qualidade "região conhecida".

**4. Conferência própria, sem `/count`.**
A Raider.IO não informa o total esperado de uma consulta. As três regras da extração (quantidade, posições e IDs distintos) substituem essa conferência.

**5. Privacidade.**
Os 100 anônimos estão todos na Europa e nenhum nos EUA, o que é coerente com as regras de privacidade europeias.

---

## O Job (`databricks.yml`)

Um Job, `pipeline_wow`, com 8 tasks em serverless:

```
setup
  └─ extracao_us ─ extracao_eu
        │               │
    bronze_us       bronze_eu
        │               │
    silver_us ───── silver_eu
                        │
                      gold
```

- As extrações rodam em sequência, para não dobrar as chamadas à API e tomar 429.
- As Silver rodam em sequência, porque as duas fazem MERGE nas mesmas tabelas.
- `max_concurrent_runs: 1`: duas execuções nunca rodam ao mesmo tempo.

### Parâmetros

| Parâmetro | Onde | Padrão | O que faz |
|---|---|---|---|
| `regiao` | em cada task | `us` / `eu` | Define a pasta da landing, o checkpoint e as tabelas da região. Fica na task, porque muda entre as tasks. |
| `temporada` | no Job | `season-mn-2` | Temporada de Mítica+ consultada na API. |
| `extrair` | no Job | `sim` | Com `nao`, a extração não chama a API e o pipeline roda só com o que está na landing. |

---

## Como rodar

### Pré-requisitos

- Um workspace Databricks com Unity Catalog e serverless (o projeto foi feito no **Free Edition**).
- [Databricks CLI](https://docs.databricks.com/dev-tools/cli/install.html) versão 0.218 ou mais nova.

### Passo a passo

```bash
# 1. Autenticar (abre o navegador; o host fica no perfil, não no repositório)
databricks auth login --host https://<seu-workspace>.cloud.databricks.com --profile wow

# 2. Baixar o projeto
git clone https://github.com/GabrielItaqui/wow-lakehouse.git
cd wow-lakehouse

# 3. Validar o bundle (não altera nada no workspace)
databricks bundle validate -p wow

# 4. Publicar: envia os notebooks e cria o Job
databricks bundle deploy -p wow

# 5. Rodar o pipeline completo
databricks bundle run pipeline_wow -p wow

# Rodar sem chamar a API, só com o que já está na landing
databricks bundle run pipeline_wow -p wow --params extrair=nao
```

**Deu certo se** o terminal terminar com `TERMINATED SUCCESS` e o Job `[dev <seu_usuario>] pipeline_wow` mostrar as 8 tasks em verde. Uma execução completa leva cerca de 4 minutos.

Rodar de novo é seguro: a landing é sobrescrita com nomes fixos, a Bronze só lê arquivos novos, os MERGEs só mexem no que mudou e a Gold é recalculada.

---

## Resultado (execução de 13/12/2026)

Top 3 especializações de cada função, pelo percentual das 800 corridas de cada região em que aparecem:

| Função | # | EUA | Europa |
|---|---|---|---|
| dps | 1 | Arms Warrior (87,4%) | Arms Warrior (87,1%) |
| dps | 2 | Subtlety Rogue (76,6%) | Subtlety Rogue (77,8%) |
| dps | 3 | Elemental Shaman (49,1%) | Elemental Shaman (77,4%) |
| healer | 1 | Holy Paladin (48,5%) | Holy Paladin (75,8%) |
| healer | 2 | Restoration Shaman (44,4%) | Restoration Shaman (22,0%) |
| healer | 3 | Mistweaver Monk (3,1%) | Mistweaver Monk (1,5%) |
| tank | 1 | Guardian Druid (53,4%) | Guardian Druid (51,3%) |
| tank | 2 | Blood Death Knight (38,9%) | Blood Death Knight (38,8%) |
| tank | 3 | Protection Paladin (5,4%) | Brewmaster Monk (6,4%) |

**Leitura:** Arms Warrior e Subtlety Rogue são quase obrigatórios nas duas regiões, e os tanks seguem o mesmo padrão. A maior diferença está no Shaman: a Europa o leva mais como DPS (Elemental) e menos como healer (Restoration), concentrando a cura no Holy Paladin; os EUA dividem a cura entre Holy Paladin e Restoration Shaman.

O ranking muda enquanto a temporada acontece, então novas execuções podem trazer números diferentes.

---

## Limitações conhecidas

- **Revisões de corridas antigas:** o Auto Loader reconhece arquivos pelo caminho. Se a extração sobrescrever uma página com conteúdo novo, a Bronze não relê esse arquivo. Tratar revisões exigiria uma carga incremental com arquivos novos a cada execução.
- **Recorte do top 100:** a análise cobre a elite de cada dungeon, não o jogador médio.
- **Corridas que saem do top 100** continuam na Silver com a última posição conhecida.

---

## Créditos

- Dados: [Raider.IO](https://raider.io).
- Desenvolvido com apoio de IA (Claude) como assistente de código e de estudo.