---
marp: true
theme: default
paginate: true
header: 'Escola do Futuro · Ciência de Dados'
footer: 'Ingestão de Dados · Aula 11-12'
style: |
  section { font-size: 28px; }
  h1 { color: #1a5276; }
  h2 { color: #2874a6; }
  code { font-size: 20px; }
---

<!-- _class: lead -->
# Ingestão de Dados

## Aula 11-12
### Carga em NoSQL e formatos de intercambio

**Técnico em Ciência de Dados**  
Escola do Futuro · UFG / SECTI / Goiás

**Carga:** 4 horas

---

## Roteiro da aula (4h)

| Tempo | Atividade |
|-------|-----------|
| 0:00 – 0:20 | Retomada da carga relacional e objetivos de hoje |
| 0:20 – 1:05 | Documento, coleção e JSON de intercambio |
| 1:05 – 1:20 | **Intervalo** |
| 1:20 – 2:15 | Laboratório: carga no MongoDB |
| 2:15 – 2:30 | **Intervalo** |
| 2:30 – 3:15 | Formato colunar, BigQuery e critérios de escolha |
| 3:15 – 4:00 | Exercício comparativo, entrega e encerramento |

---

## Objetivos da aula

Ao final, você será capaz de:

1. **Descrever** documento, campo e coleção no MongoDB
2. **Carregar** um JSON em uma coleção, com índice único
3. **Usar** o JSON como formato de intercambio entre origem e destino
4. **Reconhecer** a ideia de armazenamento colunar para análise
5. **Escolher** destino relacional, documento ou analítico para um caso

---

## Retomada — Aula 09-10

A agenda virou tabela. O banco aceitou três linhas e recusou o resto.

| Ficou em `agenda` | Ficou de fora |
|-------------------|---------------|
| Caio, Davi, Eva | Ana (`ok`) e Bia (data inválida) |
| Uma data por `id` | A segunda data do `id` 2 |

**Pergunta de abertura (3 min):**

> A ouvidoria manda JSON. Um registro tem `bairro`, outro tem `anexo`, outro não tem nenhum dos dois. O `CREATE TABLE` precisa saber todas as colunas antes. O documento também?

---

## Dois destinos, o mesmo arquivo

```text
ouvidoria.json → tabela com colunas fixas
ouvidoria.json → coleção de documentos
```

O arquivo JSON é o **intercambio**: a origem e os dois destinos leem o mesmo texto. A diferença está no que cada destino exige antes de gravar.

---

## Vocabulário

| Relacional (aula passada) | MongoDB (hoje) |
|---------------------------|----------------|
| Banco | Banco |
| Tabela `agenda` | Coleção `ouvidoria` |
| Linha | Documento |
| Coluna | Campo |
| Chave primária | `_id` e, se quisermos, índice único |

O MongoDB grava o documento próximo do JSON que chegou. O `_id` é a identidade interna do documento, criada na carga se o arquivo não trouxer uma.

---

## Um documento

```json
{
  "protocolo": "OV-1",
  "texto": "Ônibus atrasou no Centro",
  "bairro": "Centro",
  "ts": "2026-03-02T08:00:00"
}
```

O registro ao lado, no mesmo arquivo, pode vir sem `bairro` e com `anexo`. Na coleção, os dois convivem. Não há `ALTER TABLE` para “abrir” um campo novo.

---

## JSON de intercambio

O JSON viaja entre quem produz e quem carrega.

| Cuidado | Por quê |
|---------|---------|
| UTF-8 | `Ônibus` e `Goiânia` permanecem legíveis |
| `ensure_ascii=False` na gravação | O arquivo não vira `\u00d4nibus` |
| Uma lista de objetos | É o contrato desta aula |
| `_id` do MongoDB | Não faz parte do JSON de origem; na exportação, converta ou retire |

CSV com `;` continuou sendo o intercambio da agenda. JSON é o intercambio quando o registro é um objeto, com campos que variam.

---

## Conexão

```bash
pip install pymongo
```

```python
from pymongo import MongoClient

cliente = MongoClient("mongodb://localhost:27017/", serverSelectionTimeoutMS=5000)
banco = cliente["ingestao"]
colecao = banco["ouvidoria"]
print(banco.list_collection_names())
```

`ingestao` é o mesmo nome de banco da aula relacional, em outro servidor. Coleção nova não precisa de `CREATE TABLE`.

---

## Falha de conexão

| Mensagem | O que verificar |
|----------|-----------------|
| Connection refused / timeout | O serviço do MongoDB está no ar? A porta é `27017`? |
| ServerSelectionTimeoutError | Host e porta no quadro |
| Authentication failed | Usuário e senha, se o laboratório exigir |

Teste no mongosh ou no Compass:

```javascript
use ingestao
db.ouvidoria.countDocuments()
```

---

## Carga dos documentos

```python
import json
from pathlib import Path

documentos = json.loads(Path("dados/ouvidoria.json").read_text(encoding="utf-8"))
resultado = colecao.insert_many(documentos)
print(len(resultado.inserted_ids))
```

Sem índice único, os quatro objetos entram — inclusive o `protocolo` `OV-1` repetido. A coleção não aplica sozinha a trava que a chave primária aplicou na agenda.

---

## Campo que não veio

```python
ausentes = colecao.find({"bairro": {"$exists": False}}, {"_id": 0})
for doc in ausentes:
    print(doc["protocolo"], doc["texto"])
```

`$exists: False` acha o documento em que o campo **não está**. Na tabela relacional, o equivalente seria uma coluna `bairro` já prevista, com NULL.

A consulta analítica “manifestações por bairro” precisa saber que esse campo pode faltar.

---

## Índice único, como a chave

```python
from pymongo.errors import DuplicateKeyError

colecao.create_index("protocolo", unique=True)

for doc in documentos:
    try:
        colecao.insert_one(doc)
    except DuplicateKeyError:
        print("ignorado:", doc["protocolo"])
```

A primeira carga, com a coleção vazia e o índice criado **antes**, grava `OV-1`, `OV-2` e `OV-3`. O segundo `OV-1` é ignorado.

A segunda execução do mesmo arquivo grava 0 e ignora 4. O paralelo com `carga_log` da aula passada é de propósito.

---

## Registro da carga

```python
banco["carga_log"].insert_one({
    "fonte": "dados/ouvidoria.json",
    "destino": "mongodb",
    "colecao": "ouvidoria",
    "lidos": 4,
    "gravados": 3,
    "ignorados": 1,
    "status": "sucesso",
})
```

O log também é um documento. Fonte, destino, quantidades e status continuam sendo o mínimo para responder “o que entrou?”.

---

## Formato colunar — a noção

Na tabela, a linha viaja inteira: `id`, nome, cidade, status e data juntos.

No armazenamento **colunar**, os valores de uma mesma coluna ficam juntos:

```text
cidade: [Anápolis, Aparecida de Goiânia, Luziânia]
nome:   [Caio, Davi, Eva]
```

A pergunta “quantas agendas por cidade?” lê a coluna `cidade` e não precisa abrir `nome` nem `status`. Isso favorece agregação em volume grande. O arquivo usual desse formato é o **Parquet**.

---

## BigQuery, destino analítico

O BigQuery é um destino de **consulta analítica** em nuvem: recebe CSV, JSON ou Parquet e responde SQL sobre esse volume.

| No laboratório | No destino analítico |
|----------------|----------------------|
| MongoDB Community, na máquina | BigQuery, se a unidade tiver o sandbox |
| Documento fiel ao JSON | Varredura por coluna, em escala |
| Aula obrigatória | Referência do plano; a noção colunar já vale sem a conta |

A escolha de hoje não depende de abrir o BigQuery. Depende de saber **que pergunta** o destino responde.

---

## Critérios iniciais

| Pergunta dominante | Destino mais alinhado |
|--------------------|------------------------|
| Colunas estáveis, chave e `SELECT` com regra rígida | Relacional |
| JSON com campos diferentes em cada registro | Coleção MongoDB |
| Contagem e soma em muitas linhas, lendo poucas colunas | Colunar / analítico (Parquet, BigQuery) |
| O arquivo precisa ser lido pelos dois mundos | JSON (ou CSV) de intercambio |

Um fluxo pode ter os três: JSON na porta, documento no estágio, tabela ou arquivo colunar na consulta.

---

## Estudo de caso — três perguntas

A ouvidoria já está em JSON.

1. Guardar o texto como chegou, com ou sem anexo.
2. Impedir dois protocolos iguais na base oficial.
3. Contar manifestações por bairro no semestre, sem abrir o anexo.

**Discussão (5 min):** qual destino responde melhor a cada pergunta? Uma carga pode servir a mais de um.

---

## Prática guiada (Atividade 2)

Nesta ordem:

1. Subir a conexão e listar as coleções de `ingestao`
2. Inserir o JSON **sem** índice único e contar 4
3. Buscar quem não tem `bairro`
4. Apagar a coleção, criar o índice único e inserir de um em um
5. Ver o segundo `OV-1` cair em `DuplicateKeyError`

A Atividade 3 começa com a coleção vazia e **não** apaga entre as duas execuções.

---

## Exercício comparativo (Atividade 3)

Entregar `carregar_nosql.py` que:

1. Lê `dados/ouvidoria.json` em UTF-8
2. Cria o índice único em `protocolo` se ainda não existir
3. Insere documento a documento e separa gravados de ignorados
4. Grava um documento em `carga_log`
5. Roda duas vezes

No caderno, a tabela compara essa carga com a agenda relacional e indica quando o formato colunar seria o destino da pergunta analítica.

---

## Fixação — Exercício 4 (10 min)

| Situação | Conceito |
|----------|----------|
| A) `OV-2` entra sem o campo `bairro` | ( ) Documento ( ) Coluna NULL já prevista |
| B) O segundo `OV-1` dispara `DuplicateKeyError` | ( ) Índice único ( ) Parquet |
| C) O `.json` é lido pela coleção e poderia ser lido por outro destino | ( ) Intercambio ( ) `_id` |
| D) A contagem por bairro no semestre não precisa do anexo | ( ) Colunar / analítico ( ) Chave primária |

*Gabarito no caderno de exercícios.*

---

## Síntese da aula

Hoje você:

- Carregou JSON em **coleção** no MongoDB
- Viu campo ausente ao lado de campo extra, no mesmo lote
- Usou **índice único** para repetir a disciplina da chave
- Tratou o JSON como **intercambio**
- Separou documento, tabela e formato **colunar** conforme a pergunta

**Próxima aula (13-14):** o pipeline inteiro — origem, extração, estágio, transformação, carga, destino e monitoramento.

---

## Referências desta aula

- Plano de Ensino — Ingestão de Dados (Escola do Futuro)
- MONGODB, INC. *MongoDB Manual.* https://www.mongodb.com/docs/manual/
- MONGODB, INC. *PyMongo documentation.* https://pymongo.readthedocs.io/
- APACHE SOFTWARE FOUNDATION. *Apache Parquet Documentation.* https://parquet.apache.org/docs/
- GOOGLE CLOUD. *BigQuery documentation.* https://cloud.google.com/bigquery/docs

---

<!-- _class: lead -->
# Obrigado!

### Dúvidas?

Entregue o **`carregar_nosql.py`**, as duas contagens e a tabela comparativa do caderno.

Na próxima aula, esses destinos entram no desenho do pipeline como caixas com nome, não como ferramentas soltas.

**Escola do Futuro · Ciência de Dados**
