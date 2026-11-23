---
marp: true
theme: default
paginate: true
header: 'Escola do Futuro · Ciência de Dados'
footer: 'Ingestão de Dados · Aula 09-10'
style: |
  section { font-size: 28px; }
  h1 { color: #1a5276; }
  h2 { color: #2874a6; }
  code { font-size: 20px; }
---

<!-- _class: lead -->
# Ingestão de Dados

## Aula 09-10
### Carga em SGBD relacional

**Técnico em Ciência de Dados**  
Escola do Futuro · UFG / SECTI / Goiás

**Carga:** 4 horas

---

## Roteiro da aula (4h)

| Tempo | Atividade |
|-------|-----------|
| 0:00 – 0:20 | Retomada da Aula 07-08 e objetivos de hoje |
| 0:20 – 1:05 | Tabela de destino, chave e duplicidade |
| 1:05 – 1:20 | **Intervalo** |
| 1:20 – 2:10 | Conexão Python–SGBD e INSERT |
| 2:10 – 2:25 | **Intervalo** |
| 2:25 – 3:15 | Conferência em SQL e registro da carga |
| 3:15 – 4:00 | Exercício prático, segunda execução e encerramento |

---

## Objetivos da aula

Ao final, você será capaz de:

1. **Criar** a tabela de destino com chave primária
2. **Conectar** o Python ao SGBD relacional
3. **Carregar** só as linhas que passam no contrato
4. **Impedir** que a mesma chave entre duas vezes
5. **Conferir** o resultado com SQL
6. **Registrar** o que foi lido, gravado, rejeitado e ignorado

---

## Retomada — Aula 07-08

O `extrair.py` leu a agenda e **avisou**:

- `id` duplicado
- `status` `ok` fora do contrato
- `atualizado_em` inválido

O arquivo continuou no disco. Nenhum banco foi alterado.

**Pergunta de abertura (3 min):**

> Se a chave da agenda é o `id`, qual linha pode ocupar a tabela: a primeira, as duas, ou nenhuma das que quebram o contrato?

---

## O trecho de hoje no fluxo

```text
Fonte → Extração → Carga → Destino relacional → SELECT
```

| Já feito | Hoje |
|----------|------|
| Ler CSV com `;` e UTF-8 | Criar `agenda` e `carga_log` |
| Validar esquema | Inserir quem passa |
| Imprimir erros | Consultar e anotar o lote |

MongoDB fica para a Aula 11-12. O destino desta aula é tabela.

---

## SGBD da unidade

O plano aceita **PostgreSQL**, **MariaDB** ou **MySQL**. O professor indica o da turma.

| Peça | Função no laboratório |
|------|------------------------|
| Servidor do SGBD | Guarda as tabelas |
| Cliente SQL | `CREATE` e `SELECT` à mão |
| Python + conector | `INSERT` a partir do CSV |

A lógica da carga é a mesma nos três. Mudam o conector e o jeito de numerar o log.

---

## Tabela de destino

A agenda oficial tem o contrato da aula passada, agora como colunas:

| Coluna | Papel |
|--------|--------|
| `id` | Chave de negócio, única |
| `nome`, `cidade` | Texto obrigatório |
| `status` | Só entra `confirmado` |
| `atualizado_em` | Data válida |

Quem não cabe nesse contrato **não viaja** no `INSERT`.

---

## Chave primária

```sql
CREATE TABLE agenda (
  id INTEGER PRIMARY KEY,
  nome VARCHAR(120) NOT NULL,
  cidade VARCHAR(120) NOT NULL,
  status VARCHAR(20) NOT NULL,
  atualizado_em DATE NOT NULL
);
```

A chave primária é a trava do banco: dois `id` iguais não convivem nessa tabela.

Ela não corrige `ok` nem data inválida. Quem filtra isso é o script, **antes** do `INSERT`.

---

## Três destinos para cada linha

| Situação | O que o script faz | Contagem |
|----------|--------------------|----------|
| Contrato ok e `id` novo | `INSERT` | gravada |
| `status` ou data inválidos | não envia ao banco | rejeitada |
| Contrato ok, mas o `id` já está na tabela | não insere de novo | ignorada |

```text
lidos = gravados + rejeitados + ignorados
```

A conta fecha em toda execução. Se não fechar, o registro da carga está incompleto.

---

## Amostra que vamos carregar

Sete linhas. A ordem do arquivo importa: a primeira ocorrência válida do `id` fica.

| id | O que acontece |
|----|----------------|
| 1 e 1 de novo | rejeitados (`ok`) |
| 2, `2026-03-02` | gravado |
| 3 | rejeitado (`data-invalida`) |
| 4 e 5 | gravados |
| 2 de novo, `2026-03-05` | ignorado: a chave 2 já entrou |

Resultado esperado na primeira carga: **3 gravados, 3 rejeitados, 1 ignorado**.

---

## Tabela do registro

O metadado da Aula 05-06 vira tabela.

```sql
CREATE TABLE carga_log (
  id SERIAL PRIMARY KEY,
  fonte VARCHAR(200) NOT NULL,
  lidos INTEGER NOT NULL,
  gravados INTEGER NOT NULL,
  rejeitados INTEGER NOT NULL,
  ignorados INTEGER NOT NULL,
  carregado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  status VARCHAR(20) NOT NULL
);
```

No MariaDB ou no MySQL, troque `SERIAL` por `INT AUTO_INCREMENT`.

Cada execução acrescenta **uma** linha neste log. A agenda não cresce se a chave já existir.

---

## Conferir a estrutura no cliente SQL

Antes do Python, rode no cliente (psql, DBeaver ou o cliente do MariaDB/MySQL):

```sql
SELECT coluna, tipo
FROM information_schema.columns
WHERE table_name = 'agenda';
```

No MariaDB/MySQL o mesmo catálogo responde. O que interessa: `id` é chave e `atualizado_em` é data.

Se a tabela não existir, o Python vai falhar com “relation/table does not exist”. Crie antes.

---

## Conexão: PostgreSQL

```bash
pip install psycopg2-binary pandas
```

```python
import psycopg2

conn = psycopg2.connect(
    host="localhost",
    port=5432,
    dbname="ingestao",
    user="aluno",
    password="aluno",
)
```

Usuário e senha são os do **laboratório**, os que o professor escrever no quadro. Não grave senha de verdade no repositório.

---

## Conexão: MariaDB ou MySQL

```bash
pip install pymysql pandas
```

```python
import pymysql

conn = pymysql.connect(
    host="localhost",
    port=3306,
    database="ingestao",
    user="aluno",
    password="aluno",
    charset="utf8mb4",
)
```

`utf8mb4` preserva `Goiânia`. Sem isso, o acento quebra na carga mesmo com o CSV em UTF-8.

---

## Falha de conexão

| Mensagem | O que verificar |
|----------|-----------------|
| Connection refused | O serviço do SGBD está no ar? A porta é 5432 ou 3306? |
| Authentication failed | Usuário e senha do quadro |
| Database does not exist | `CREATE DATABASE ingestao;` |
| Relation/table does not exist | O `CREATE TABLE` já rodou nesse banco? |

Teste mínimo:

```python
with conn.cursor() as cur:
    cur.execute("SELECT 1")
    print(cur.fetchone())
```

`(1,)` significa que o Python chegou ao servidor.

---

## Uma linha, um INSERT

```python
sql = """
INSERT INTO agenda (id, nome, cidade, status, atualizado_em)
VALUES (%s, %s, %s, %s, %s)
"""
cur.execute(sql, (2, "Caio", "Anápolis", "confirmado", "2026-03-02"))
```

`%s` é o marcador nos dois conectores. Os valores vão na tupla, separados da frase SQL.

Montar o comando com f-string e dado do arquivo abre espaço para aspas quebrarem a carga. O marcador evita isso.

---

## A decisão, linha a linha

```python
def classificar(cur, row) -> str:
    if row["status"] != "confirmado":
        return "rejeitada"
    if pd.isna(pd.to_datetime(row["atualizado_em"], errors="coerce")):
        return "rejeitada"
    cur.execute("SELECT 1 FROM agenda WHERE id = %s", (int(row["id"]),))
    if cur.fetchone():
        return "ignorada"
    cur.execute(sql, (...))
    return "gravada"
```

A consulta da chave acontece **no banco**, não só no arquivo. A segunda execução do mesmo CSV encontra o `id` que a primeira já gravou.

---

## Commit fecha o lote

```python
try:
    gravados, rejeitados, ignorados = carregar(cur, agenda)
    registrar(cur, fonte, lidos, gravados, rejeitados, ignorados, "sucesso")
    conn.commit()
except Exception:
    conn.rollback()
    raise
finally:
    conn.close()
```

Sem `commit()`, o cliente SQL em outra sessão continua vendo a tabela vazia. O `rollback()` desfaz o lote inteiro se a carga quebrar no meio. Agenda e log entram juntos.

---

## Conferência por SQL

```sql
SELECT id, nome, cidade, atualizado_em
FROM agenda
ORDER BY id;

SELECT COUNT(*) AS linhas FROM agenda;

SELECT fonte, lidos, gravados, rejeitados, ignorados, status
FROM carga_log
ORDER BY id;
```

Na primeira carga bem-sucedida:

| id | nome | atualizado_em |
|----|------|----------------|
| 2 | Caio | 2026-03-02 |
| 4 | Davi | 2026-03-02 |
| 5 | Eva | 2026-03-03 |

O `id` 2 de `2026-03-05` não substitui o primeiro. Ignorar não é atualizar.

---

## O que anotar no log

| Coluna | Primeira carga | Segunda carga do mesmo arquivo |
|--------|----------------|--------------------------------|
| lidos | 7 | 7 |
| gravados | 3 | 0 |
| rejeitados | 3 | 3 |
| ignorados | 1 | 4 |
| status | sucesso | sucesso |

Na segunda vez, os três `id` válidos já estão na tabela e passam para **ignorados**. O log ganha outra linha. `COUNT(*)` da agenda continua 3.

---

## Prática guiada (Atividade 2)

Nesta ordem:

1. Criar o banco `ingestao`, se ainda não existir
2. Criar `agenda` e `carga_log`
3. Conectar pelo Python e rodar `SELECT 1`
4. Inserir **uma** linha válida à mão e dar `commit`
5. Ver essa linha no cliente SQL
6. Tentar inserir o mesmo `id` de novo e observar a trava

Apague a linha de teste antes da Atividade 3 (`DELETE FROM agenda;`), para a contagem do script bater com o gabarito.

---

## Exercício prático (Atividade 3)

Entregar `carregar.py` que:

1. Lê `dados/agenda.csv` como na Aula 07-08
2. Classifica cada linha: gravada, rejeitada ou ignorada
3. Insere só as gravadas
4. Grava uma linha em `carga_log` e faz `commit`
5. É executado **duas vezes**

No caderno: o `SELECT` da agenda e as duas linhas do log. A segunda execução não aumenta `COUNT(*)`.

---

## Fixação — Exercício 4 (10 min)

| Situação | Conceito |
|----------|----------|
| A) Dois `id` iguais não cabem em `agenda` | ( ) Chave primária ( ) Log |
| B) `data-invalida` nem chega ao `INSERT` | ( ) Rejeitada ( ) Ignorada |
| C) O `id` 2 válido aparece de novo no arquivo | ( ) Ignorada ( ) Commit |
| D) Outra sessão só vê os dados depois do `commit` | ( ) Transação ( ) CSV |

*Gabarito no caderno de exercícios.*

---

## Síntese da aula

Hoje você:

- Criou a tabela de destino com **chave primária**
- Conectou o **Python** ao SGBD
- Carregou linhas válidas e separou rejeição de duplicidade
- Conferiu o lote com **SQL**
- Deixou o rastro em **`carga_log`**, inclusive na segunda execução

**Próxima aula (11-12):** o mesmo dado em documento, no MongoDB, e a comparação com a tabela relacional.

---

## Referências desta aula

- Plano de Ensino — Ingestão de Dados (Escola do Futuro)
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL Documentation.* https://www.postgresql.org/docs/
- MARIADB FOUNDATION. *MariaDB Server Documentation.* https://mariadb.com/kb/en/documentation/
- PYMYSQL. *PyMySQL Documentation.* https://pymysql.readthedocs.io/
- PSYCOPG. *psycopg2 documentation.* https://www.psycopg.org/docs/
- PANDAS DEVELOPMENT TEAM. *pandas documentation.* https://pandas.pydata.org/docs/

---

<!-- _class: lead -->
# Obrigado!

### Dúvidas?

Entregue o **`carregar.py`**, o resultado do `SELECT` e as duas linhas de `carga_log`.

Na próxima aula, a pergunta é: o que a tabela obrigou a decidir e o que um documento do MongoDB ainda guarda?

**Escola do Futuro · Ciência de Dados**
