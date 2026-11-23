# Exercício — Aula 11-12
## Carga em NoSQL e formatos de intercambio

**Componente curricular:** Ingestão de Dados  
**Curso:** Técnico em Ciência de Dados · Escola do Futuro  
**Carga da aula:** 4 horas  
**Tipo:** Laboratório no MongoDB + exercício comparativo de carga relacional e NoSQL (conforme plano de ensino)

---

## Instruções gerais

- Atividade **1** (checklist) é **individual** e obrigatória.
- Atividade **2** é prática guiada (individual ou dupla).
- Atividade **3** é a **entrega prática** principal (individual ou dupla, conforme o professor).
- Atividade **4** é individual (fixação).
- Atividade **5** é opcional (arquivo colunar ou sandbox do BigQuery, se existir).
- A Atividade 3 integra as **atividades práticas e laboratoriais (40%)**.
- O laboratório desta aula é o **MongoDB Community**. BigQuery e Parquet entram como destino analítico e formato colunar: a noção é obrigatória; a conta na nuvem, não.

### Ambiente aceito

- [ ] MongoDB local, porta `27017`  
- [ ] MongoDB em Docker, mesma porta  
- [ ] Outro host indicado pelo professor: _________________

---

## Arquivo de apoio

Salve em UTF-8 como `dados/ouvidoria.json`.

```json
[
  {
    "protocolo": "OV-1",
    "texto": "Ônibus atrasou no Centro",
    "bairro": "Centro",
    "ts": "2026-03-02T08:00:00"
  },
  {
    "protocolo": "OV-2",
    "texto": "Ponto sem abrigo",
    "ts": "2026-03-02T09:15:00"
  },
  {
    "protocolo": "OV-3",
    "texto": "Lotação no horário de pico",
    "bairro": "Campinas",
    "anexo": "foto.jpg",
    "ts": "2026-03-02T18:40:00"
  },
  {
    "protocolo": "OV-1",
    "texto": "Ônibus atrasou no Centro",
    "bairro": "Centro",
    "ts": "2026-03-02T08:05:00"
  }
]
```

Há quatro documentos. `OV-2` não traz `bairro` nem `anexo`. `OV-3` traz `anexo`. `OV-1` aparece duas vezes.

---

## Atividade 1 — Checklist do MongoDB (individual)

**Tempo sugerido:** 15 minutos  
**Objetivo:** Ter o serviço, o conector e o arquivo antes da carga.

| # | Verificação | Ok? |
|---|-------------|-----|
| 1 | O serviço do MongoDB responde em `27017` (ou na porta do quadro) | [ ] |
| 2 | `import pymongo` funciona | [ ] |
| 3 | `MongoClient(...).admin.command("ping")` devolve `ok` | [ ] |
| 4 | O banco usado se chama `ingestao` | [ ] |
| 5 | `dados/ouvidoria.json` abre com o acento de “Ônibus” | [ ] |
| 6 | mongosh ou Compass conecta no mesmo banco | [ ] |

**Nome:** _______________________________

**Se algo falhou, o que foi e como resolveu:**

> 

---

## Atividade 2 — Prática guiada (individual ou dupla)

**Tempo sugerido:** 35 minutos  
**Objetivo:** Ver o documento flexível e, em seguida, a trava do índice único.

### 2.1 Conectar e inserir sem índice

```python
import json
from pathlib import Path
from pymongo import MongoClient

cliente = MongoClient("mongodb://localhost:27017/", serverSelectionTimeoutMS=5000)
banco = cliente["ingestao"]
colecao = banco["ouvidoria_livre"]
colecao.drop()

documentos = json.loads(Path("dados/ouvidoria.json").read_text(encoding="utf-8"))
colecao.insert_many(documentos)
print(colecao.count_documents({}))
```

**a)** Quantos documentos entraram?

> 

### 2.2 Campo ausente

```python
filtro = {"bairro": {"$exists": False}}
for doc in colecao.find(filtro, {"_id": 0}):
    print(doc)
```

**b)** Qual `protocolo` não tem `bairro`? Quais campos esse documento tem?

> 

**c)** Na tabela relacional, o que precisaria existir no `CREATE TABLE` para guardar `OV-2` e `OV-3` na mesma relação?

> 

### 2.3 Índice único

Apague a coleção oficial, crie o índice e insira um a um:

```python
from pymongo.errors import DuplicateKeyError

oficial = banco["ouvidoria"]
oficial.drop()
oficial.create_index("protocolo", unique=True)

gravados = ignorados = 0
for doc in documentos:
    try:
        oficial.insert_one(doc)
        gravados += 1
    except DuplicateKeyError:
        ignorados += 1

print(gravados, ignorados, oficial.count_documents({}))
```

**d)** Gravados, ignorados e `count_documents`:

> 

**e)** Qual `protocolo` foi ignorado? A coleção ficou com qual horário em `ts` para ele, `08:00` ou `08:05`?

> 

Antes da Atividade 3, esvazie as duas coleções:

```python
banco["ouvidoria_livre"].drop()
banco["ouvidoria"].drop()
banco["carga_log"].drop()
```

---

## Atividade 3 — Comparativo relacional × NoSQL (individual ou dupla)

**Tempo sugerido:** 45 minutos  
**Objetivo:** Carregar o JSON no MongoDB e comparar com a carga relacional da Aula 09-10.

### Requisitos da entrega

Entregar `carregar_nosql.py` (ou notebook) + este formulário.

O programa deve:

1. Ler `dados/ouvidoria.json` com `encoding="utf-8"`
2. Usar o banco `ingestao` e a coleção `ouvidoria`
3. Criar o índice único em `protocolo` somente se ele ainda não existir
4. Inserir um documento por vez, contando gravados e ignorados (`DuplicateKeyError`)
5. Inserir **um** documento em `carga_log` com fonte, destino `"mongodb"`, lidos, gravados, ignorados e status `"sucesso"`
6. Rodar **duas vezes**, sem `drop()` entre elas

Não apague a coleção no início de `main()`. Quem limpa é o estudante, uma vez, antes da primeira execução — como o `DELETE` da aula passada.

### Resultados da primeira execução

| Item | Resultado |
|------|-----------|
| Lidos | |
| Gravados | |
| Ignorados | |
| Protocolos na coleção | |
| `ts` gravado de `OV-1` | |
| Documento sem `bairro` | |

### Resultados da segunda execução

| Item | Resultado |
|------|-----------|
| Gravados | |
| Ignorados | |
| `count_documents` de `ouvidoria` | |
| Documentos em `carga_log` | |

### Tabela comparativa

| Critério | Agenda relacional (Aula 09-10) | Ouvidoria no MongoDB | Colunar / analítico |
|----------|--------------------------------|----------------------|---------------------|
| Unidade gravada | | | |
| Campo que nem sempre vem | | | |
| Chave repetida | | | |
| Formato de intercambio usado | | | |
| Pergunta que esse destino atende melhor | | | |

**Para a ouvidoria, qual destino você escolheria para a base oficial, e qual deixaria para a contagem do semestre? Duas ou três linhas.**

> 

**Nomes (se dupla):**

| Nome |
|------|
| |
| |

---

## Atividade 4 — Associação: situação × conceito (individual)

**Tempo sugerido:** 10 minutos  
**Objetivo:** Fixar documento, índice, intercambio, campo ausente e formato colunar.

**Instrução:** Para cada item, marque **uma** letra (A–H).

**Opções:**

- **A)** Documento / coleção  
- **B)** Campo ausente  
- **C)** Índice único  
- **D)** JSON de intercambio  
- **E)** `_id` gerado na carga  
- **F)** Formato colunar (Parquet ou equivalente)  
- **G)** Destino analítico (BigQuery ou consulta sobre colunas)  
- **H)** Tabela relacional com colunas fixas  

| # | Situação | Letra |
|---|----------|-------|
| 1 | `OV-2`, `OV-3` e o primeiro `OV-1` convivem na coleção `ouvidoria`, cada um com seus campos. | |
| 2 | A busca `$exists: False` encontra `OV-2`. | |
| 3 | O segundo `OV-1` não entra e o `ts` `08:00` permanece. | |
| 4 | O mesmo `ouvidoria.json` poderia ser lido por outro destino, sem refazer a extração na origem. | |
| 5 | O Compass mostra um identificador que não estava no arquivo. | |
| 6 | `cidade` da agenda ficaria armazenada junto das outras cidades, separada do `nome`. | |
| 7 | A contagem de manifestações por bairro no semestre não precisa abrir `anexo` nem `texto`. | |
| 8 | A agenda da aula passada exigiu `status` e `atualizado_em` no `CREATE TABLE` antes do `INSERT`. | |

---

## Atividade 5 — Arquivo colunar ou BigQuery (opcional)

**Tempo sugerido:** 15 minutos  
**Objetivo:** Materializar a noção colunar, se o laboratório tiver biblioteca ou sandbox.

### Caminho A — Parquet na máquina

Se `pyarrow` estiver instalado (`pip install pyarrow`):

```python
import pandas as pd

agenda = pd.DataFrame([
    {"id": 2, "nome": "Caio", "cidade": "Anápolis", "status": "confirmado"},
    {"id": 4, "nome": "Davi", "cidade": "Aparecida de Goiânia", "status": "confirmado"},
    {"id": 5, "nome": "Eva", "cidade": "Luziânia", "status": "confirmado"},
])
agenda.to_parquet("dados/agenda.parquet", index=False)
print(pd.read_parquet("dados/agenda.parquet")["cidade"].tolist())
```

**a)** As três cidades voltaram na leitura? (Sim/Não)

> 

### Caminho B — BigQuery sandbox

Se o professor abrir o sandbox: carregue `agenda.csv` (só as três linhas que a aula relacional gravou) e rode `SELECT cidade, COUNT(*) FROM agenda GROUP BY cidade`.

**b)** O resultado coincide com a Atividade 5 da Aula 09-10? O que você não precisou trazer do documento da ouvidoria para essa conta?

> 

Se nenhum dos caminhos estiver disponível, responda só isto: por que a contagem por bairro em um semestre grande empurra para um destino colunar, e a guarda do `anexo` empurra para o MongoDB?

> 

---

## Para o professor — Gabarito e orientações

### Preparo do laboratório

- MongoDB Community no ar antes da aula. Porta usual: `27017`. Sem autenticação no laboratório fechado, ou usuário entregue no quadro.
- `pip install pymongo`. Compass ou mongosh para a conferência, no papel do cliente SQL da aula anterior.
- BigQuery fica opcional. A rubrica da Atividade 3 não exige nuvem nem `pyarrow`.
- Antes da Atividade 3, as coleções `ouvidoria` e `carga_log` do banco `ingestao` devem estar vazias. A coleção `ouvidoria_livre` é só da prática guiada.

### Atividade 2

| Item | Resposta |
|------|----------|
| a | **4** documentos |
| b | **`OV-2`**. Campos: `protocolo`, `texto`, `ts` (e o `_id` que o MongoDB acrescentou, se o aluno não projetou `{"_id": 0}` — o código do enunciado exclui `_id`) |
| c | Colunas previstas para o que varia: `bairro` e `anexo` anuláveis, além de `protocolo`, `texto` e `ts` |
| d | Gravados **3**, ignorados **1**, contagem **3** |
| e | Ignorado o segundo **`OV-1`**. Permanece o `ts` **`2026-03-02T08:00:00`** |

### Atividade 3 — Contagens

Primeira execução, coleção vazia, índice único criado antes dos inserts:

| Classe | Protocolos |
|--------|------------|
| Gravados | `OV-1` (08:00), `OV-2`, `OV-3` |
| Ignorado | segundo `OV-1` (08:05) |

| Execução | lidos | gravados | ignorados | documentos em `ouvidoria` |
|----------|-------|----------|-----------|---------------------------|
| 1ª | 4 | 3 | 1 | 3 |
| 2ª | 4 | 0 | 4 | 3 |

`carga_log` fica com **2** documentos e `destino` `"mongodb"`. `OV-2` segue sem `bairro`. `OV-3` segue com `anexo`.

| Critério | Relacional | MongoDB | Colunar / analítico |
|----------|------------|---------|---------------------|
| Unidade | Linha com colunas fixas | Documento | Colunas armazenadas juntas (Parquet / motor analítico) |
| Campo variável | Coluna NULL já declarada | Campo simplesmente ausente | Em geral o esquema da coluna usada na conta |
| Chave repetida | Chave primária | Índice único em `protocolo` | Não é o ponto desta carga |
| Intercambio | CSV da agenda | JSON da ouvidoria | CSV, JSON ou Parquet na entrada do analítico |
| Pergunta | “Qual é a agenda oficial do `id`?” | “Guarde o registro como chegou” | “Quantos por bairro, sem abrir o anexo?” |

Aceitar a escolha da base oficial no MongoDB quando o grupo citar campo variável, desde que o índice único seja mencionado. Aceitar tabela relacional se justificarem colunas fechadas e NULL. A contagem do semestre deve apontar para o destino colunar ou analítico.

### Atividade 4 — Gabarito sugerido

| # | Resposta | Justificativa breve |
|---|----------|---------------------|
| 1 | **A** | Três documentos de formas diferentes na mesma coleção |
| 2 | **B** | O campo `bairro` não existe em `OV-2` |
| 3 | **C** | O índice único barra o segundo protocolo |
| 4 | **D** | O arquivo é o intercambio |
| 5 | **E** | `_id` criado na inserção |
| 6 | **F** | Valores da mesma coluna agrupados |
| 7 | **G** | Consulta analítica que não precisa do documento inteiro |
| 8 | **H** | A agenda exigiu o esquema antes da carga |

### Atividade 5 — Orientações

- Caminho A: a lista impressa é Anápolis, Aparecida de Goiânia, Luziânia.
- Caminho B: a contagem por cidade repete a aula relacional (1 por cidade). O anexo e o texto da ouvidoria não entram nessa conta — é o argumento do formato colunar.
- Resposta conceitual, se não houver ferramenta: volume e poucas colunas empurram para o colunar; documento variável e anexo empurram para o MongoDB.

### Critérios rápidos da prática

| Critério | Indicador |
|----------|-----------|
| Conexão | Ping ok no checklist |
| Flexibilidade | `OV-2` permanece sem `bairro` e `OV-3` com `anexo` |
| Chave | Segunda execução não aumenta a coleção |
| Registro | Dois documentos em `carga_log`, soma lidos = gravados + ignorados |
| Comparação | Tabela preenchida com os três destinos e uma escolha justificada |

---

## Referências

- Plano de Ensino — Ingestão de Dados (Escola do Futuro)
- MONGODB, INC. *MongoDB Manual.* Disponível em: https://www.mongodb.com/docs/manual/. Acesso em: 23 nov. 2026.
- MONGODB, INC. *PyMongo documentation.* Disponível em: https://pymongo.readthedocs.io/. Acesso em: 23 nov. 2026.
- APACHE SOFTWARE FOUNDATION. *Apache Parquet Documentation.* Disponível em: https://parquet.apache.org/docs/. Acesso em: 23 nov. 2026.
- GOOGLE CLOUD. *BigQuery documentation.* Disponível em: https://cloud.google.com/bigquery/docs. Acesso em: 23 nov. 2026.

---

**UFG · SECTI · GOIÁS — O ESTADO QUE DÁ CERTO**
