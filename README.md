# wow-lakehouse

Pipeline de dados em arquitetura medalhão (landing → bronze → silver → gold) no **Databricks**, construído sobre a API pública da **Raider.IO** para analisar as melhores corridas de **Mítica+ de World of Warcraft**.

Projeto final da trilha Engenheiro de Dados Pleno.

---

## A pergunta de negócio

> Nas 100 melhores corridas de Mítica+ de cada dungeon da temporada, **quais dungeons chegam às chaves mais altas** e **quais especializações dominam os grupos** em cada região (EUA e Europa)?

---

## Checklist dos requisitos do projeto

Onde cada requisito do projeto final está implementado:

| Requisito | Onde está |
|---|---|
| API pública com uma pergunta de negócio | Raider.IO, sem chave. Pergunta acima. |
| Unity Catalog com schemas bronze, silver e gold e volume landing | `notebooks/00_setup.ipynb`, célula 1 |
| Extração para a landing, em pastas, conferida contra a API | `notebooks/01_extracao.ipynb`, células 3 (três regras por dungeon) e 5 (conferência da landing) |
| Bronze parametrizada | `notebooks/02_bronze.ipynb`, célula 1 (widget `regiao`) |
| Bronze conferida contra os arquivos da landing | `notebooks/02_bronze.ipynb`, célula 3 |
| Silver com contrato: schema explícito no `CREATE TABLE`, tipos e comentário em cada coluna | `notebooks/03_silver.ipynb`, células 2 e 3 |
| `GRANT` definido | `notebooks/03_silver.ipynb`, célula 4, e `notebooks/04_gold.ipynb`, célula 4 |
| Escopo descrito com contagem de linhas | Seção [Silver](#silver-03_silver) deste README, e as contagens antes e depois impressas em `03_silver`, células 6 e 7 |
| Data quality com regras escritas (chave não nula, chave sem repetição, valor em intervalo plausível) | `notebooks/03_silver.ipynb`: `CHECK constraints` nas células 2 e 3 e conferência antes de gravar nas células 5 a 7 |
| Método de gravação escolhido e justificado | Seção [Métodos de gravação](#métodos-de-gravação-por-camada) |
| Pelo menos 2 tabelas Gold em SQL, com `CREATE TABLE` e `COMMENT` | `notebooks/04_gold.ipynb`, células 1 e 2 |
| Job descrito em `databricks.yml`, parametrizado e rodando | `databricks.yml` e a seção [Evidências de execução](#evidências-de-execução) |
| Nenhuma chave ou segredo no repositório | A API não usa chave; a autenticação do Databricks fica no perfil local da CLI |
| README com o que é o projeto e como rodar | Este arquivo, seção [Como rodar](#como-rodar) |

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

**Data quality.** As regras são aplicadas em duas camadas de proteção:

1. **Conferência antes de gravar** (Python, `03_silver`, células 5 a 7): conta as violações de cada regra e, se houver qualquer uma, interrompe a execução antes do MERGE. Nada é gravado.
2. **Regras no contrato da tabela** (`NOT NULL` e `CHECK constraints` do Delta, células 2 e 3): o próprio banco recusa qualquer gravação que quebre a regra, venha de onde vier. As regras ficam visíveis no Catálogo.

| Regra | Corridas | Participantes | Onde é garantida |
|---|---|---|---|
| Chave primária não nula | ✔ | ✔ | conferência + `NOT NULL` |
| Chave primária sem repetição | ✔ | ✔ | conferência + deduplicação + MERGE pela chave |
| Região conhecida (`us` ou `eu`) | ✔ | ✔ | conferência + `CHECK` |
| Nível da chave entre 2 e 40 | ✔ | | conferência + `CHECK` |
| Posição entre 1 e 100 | ✔ | | conferência + `CHECK` |
| Tempo maior que zero | ✔ | | conferência + `CHECK` |
| Função conhecida (`tank`, `healer`, `dps`) | | ✔ | conferência + `CHECK` |
| Vaga entre 0 e 4 | | ✔ | conferência + `CHECK` |
| Exatamente 5 jogadores por corrida | | ✔ | conferência |

A unicidade da chave não pode ser um `CHECK`, porque a `PRIMARY KEY` do Unity Catalog é informativa. Ela é garantida pela deduplicação (uma linha por chave, a mais recente) e pelo `MERGE`, que usa a chave no `ON`.

A lógica comum (remover duplicatas, conferir qualidade, gravar com MERGE) está em três funções reutilizáveis, escritas uma vez só.

### Gold: `04_gold` (SQL)

Recriadas do zero a cada execução com `CREATE OR REPLACE TABLE ... AS SELECT`, com comentário na tabela e em cada coluna.

| Tabela | Grão | Responde |
|---|---|---|
| `gold.dungeons_por_regiao` | dungeon × região | Quais dungeons chegam às chaves mais altas? Nível máximo e médio, % no tempo e tempo médio. |
| `gold.especializacoes_por_regiao` | especialização × região | Quais especializações dominam? Vagas, corridas, % das corridas e ranking dentro da função. |

As duas regiões ficam **lado a lado, nunca somadas**. **Conferência:** por região, cada Gold soma o mesmo que a Silver (800 corridas e 4.000 vagas). Se não bater, a execução para com `raise_error`.

---

## Métodos de gravação por camada

Cada camada usa o método de gravação que combina com o papel dela:

| Camada | Método | Por quê |
|---|---|---|
| Landing | Sobrescrita de arquivo com **nome fixo** (`pagina=NN.json`) | Rodar de novo substitui os mesmos arquivos em vez de criar cópias. A extração é idempotente. |
| Bronze | **Append com memória** (Auto Loader + checkpoint) | Só lê arquivos que ainda não leu. Guarda o histórico do que chegou sem duplicar. Um `append` comum duplicaria tudo a cada execução; um `overwrite` apagaria o histórico. |
| Silver | **MERGE** (upsert) pela chave primária | Insere o que é novo e só atualiza o que mudou. Rodar de novo sem mudanças não mexe em nenhuma linha. |
| Gold | **Overwrite** (`CREATE OR REPLACE TABLE ... AS SELECT`) | Tabelas pequenas, derivadas da Silver: recalcular do zero é barato e garante que o resumo reflete a Silver atual. A tabela nunca fica inexistente no meio da troca. |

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
- **Agendamento diário** às 6h (horário de Brasília), declarado no arquivo e **pausado**: para ativar, basta mudar `pause_status` para `UNPAUSED` e publicar de novo.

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

## Evidências de execução

Saída real do `databricks bundle run` em 13/12/2026, com a extração chamando a API (`extrair=sim`):

```
"[dev itaquigabriel] pipeline_wow" QUEUED              16:17:46
"[dev itaquigabriel] pipeline_wow" RUNNING             16:17:58
"[dev itaquigabriel] pipeline_wow" TERMINATED SUCCESS  16:21:58
Tasks: setup, extracao_us, bronze_us, silver_us,
       extracao_eu, bronze_eu, silver_eu, gold
```

Resultado das conferências em cada camada, por região:

| Conferência | `us` | `eu` |
|---|---|---|
| Landing: dungeons × arquivos | 8 × 5 | 8 × 5 |
| Corridas baixadas e aprovadas nas três regras | 800 | 800 |
| Bronze: linhas = arquivos da landing | 40 = 40 | 40 = 40 |
| Bronze: corridas = 20 × páginas | 800 | 800 |
| Silver `corridas`: antes / depois da deduplicação | 800 / 800 | 800 / 800 |
| Silver `participantes`: antes / depois da deduplicação | 4.000 / 4.000 | 4.000 / 4.000 |
| Jogadores anônimos mantidos | 0 | 100 |
| Violações de data quality | 0 | 0 |
| Gold × Silver (corridas e vagas) | ok | ok |
| MERGE numa segunda execução sem mudanças | 0 linhas | 0 linhas |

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