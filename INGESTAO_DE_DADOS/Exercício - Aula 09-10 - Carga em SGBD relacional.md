# Exercício — Aula 09-10
## Carga em SGBD relacional

**Componente curricular:** Ingestão de Dados  
**Curso:** Técnico em Ciência de Dados · Escola do Futuro  
**Carga da aula:** 4 horas  
**Tipo:** Checklist de conexão + prática de carga relacional (conforme plano de ensino)

---

## Instruções gerais

- Atividade **1** (checklist) é **individual** e obrigatória.
- Atividade **2** é prática guiada (individual ou dupla).
- Atividade **3** é a **entrega prática** principal (individual ou dupla, conforme o professor).
- Atividade **4** é individual (fixação).
- Atividade **5** é opcional.
- A Atividade 3 integra as **atividades práticas e laboratoriais (40%)**.
- O SGBD é o que o professor indicar: **PostgreSQL**, **MariaDB** ou **MySQL**.
- Usuário e senha são os do laboratório. Não publique a senha no repositório.

### Ambiente aceito

- [ ] PostgreSQL + `psycopg2`  
- [ ] MariaDB ou MySQL + `pymysql`  
- [ ] Cliente SQL usado: _________________

---

## Arquivo de apoio

Salve em UTF-8, ao lado do script, como `dados/agenda.csv`.

```csv
id;nome;cidade;status;atualizado_em
1;Ana;Goiânia;ok;2026-03-01
1;Ana;Goiânia;ok;2026-03-01
2;Caio;Anápolis;confirmado;2026-03-02
3;Bia;Goiânia;confirmado;data-invalida
4;Davi;Aparecida de Goiânia;confirmado;2026-03-02
2;Caio;Anápolis;confirmado;2026-03-05
5;Eva;Luziânia;confirmado;2026-03-03
```

### Regra da carga

| Condição | Classe |
|----------|--------|
| `status` diferente de `confirmado`, ou data que `to_datetime` não lê | rejeitada |
| Contrato ok e `id` ainda ausente em `agenda` | gravada |
| Contrato ok e `id` já presente em `agenda` | ignorada |

A primeira linha válida de um `id` é a que fica. A de `2026-03-05` não substitui a de `2026-03-02`.

---

## Atividade 1 — Checklist da conexão (individual)

**Tempo sugerido:** 15 minutos  
**Objetivo:** Ter banco, tabelas e conector antes de carregar o arquivo.

| # | Verificação | Ok? |
|---|-------------|-----|
| 1 | O serviço do SGBD está no ar | [ ] |
| 2 | Existe o banco `ingestao` | [ ] |
| 3 | `CREATE TABLE agenda` rodou sem erro | [ ] |
| 4 | `CREATE TABLE carga_log` rodou sem erro | [ ] |
| 5 | `import psycopg2` ou `import pymysql` funciona | [ ] |
| 6 | `SELECT 1` pelo Python devolve uma linha | [ ] |
| 7 | `agenda` está vazia antes da Atividade 3 | [ ] |

**Nome:** _______________________________

**SGBD e porta:** _______________________________

**Se algo falhou, o que foi e como resolveu:**

> 

### SQL — PostgreSQL

```sql
CREATE DATABASE ingestao;

CREATE TABLE agenda (
  id INTEGER PRIMARY KEY,
  nome VARCHAR(120) NOT NULL,
  cidade VARCHAR(120) NOT NULL,
  status VARCHAR(20) NOT NULL,
  atualizado_em DATE NOT NULL
);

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

### SQL — MariaDB ou MySQL

O `CREATE DATABASE` e a tabela `agenda` são os mesmos. Troque só o log:

```sql
CREATE TABLE carga_log (
  id INT AUTO_INCREMENT PRIMARY KEY,
  fonte VARCHAR(200) NOT NULL,
  lidos INTEGER NOT NULL,
  gravados INTEGER NOT NULL,
  rejeitados INTEGER NOT NULL,
  ignorados INTEGER NOT NULL,
  carregado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  status VARCHAR(20) NOT NULL
);
```

---

## Atividade 2 — Prática guiada (individual ou dupla)

**Tempo sugerido:** 35 minutos  
**Objetivo:** Inserir uma linha à mão, vê-la no SQL e esbarrar na chave.

### 2.1 Conectar

PostgreSQL:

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

MariaDB ou MySQL:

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

Troque usuário, senha, host e porta pelos valores do quadro.

**a)** O `SELECT 1` funcionou? (Sim/Não)

> 

### 2.2 Inserir e confirmar

```python
sql = """
INSERT INTO agenda (id, nome, cidade, status, atualizado_em)
VALUES (%s, %s, %s, %s, %s)
"""
with conn.cursor() as cur:
    cur.execute(sql, (99, "Teste", "Goiânia", "confirmado", "2026-03-01"))
conn.commit()
```

No cliente SQL:

```sql
SELECT id, nome, cidade FROM agenda WHERE id = 99;
```

**b)** A linha 99 apareceu? (Sim/Não). Se você comentar o `commit()` e consultar em **outra** sessão, ela aparece?

> 

### 2.3 Chave repetida

Rode o mesmo `INSERT` do `id` 99 outra vez, sem apagar a linha.

**c)** Qual mensagem o SGBD devolveu?

> 

### 2.4 Limpar o teste

```sql
DELETE FROM agenda WHERE id = 99;
```

**d)** `SELECT COUNT(*) FROM agenda` depois do `DELETE`:

> 

---

## Atividade 3 — Prática de carga (individual ou dupla)

**Tempo sugerido:** 45 minutos  
**Objetivo:** Carregar o CSV, conferir com SQL e registrar as duas execuções.

### Requisitos da entrega

Entregar `carregar.py` (ou notebook) + este formulário.

O programa deve:

1. Ler `dados/agenda.csv` com `sep=";"` e `encoding="utf-8"`
2. Para cada linha, classificar gravada, rejeitada ou ignorada
3. Inserir somente as gravadas, com `%s` e tupla
4. Inserir **uma** linha em `carga_log` com fonte, lidos, gravados, rejeitados, ignorados e status `sucesso`
5. Dar `commit` uma vez, no fim do lote; em erro, `rollback`
6. Rodar duas vezes seguidas sobre a mesma tabela, sem apagar a agenda entre elas

Consulta obrigatória depois de **cada** execução:

```sql
SELECT id, nome, cidade, atualizado_em
FROM agenda
ORDER BY id;

SELECT lidos, gravados, rejeitados, ignorados, status
FROM carga_log
ORDER BY id;
```

### Resultados da primeira execução

| Item | Resultado |
|------|-----------|
| Lidos | |
| Gravados | |
| Rejeitados | |
| Ignorados | |
| `id` presentes em `agenda` | |
| Data gravada do `id` 2 | |

### Resultados da segunda execução

| Item | Resultado |
|------|-----------|
| Lidos | |
| Gravados | |
| Rejeitados | |
| Ignorados | |
| `COUNT(*)` de `agenda` | |
| Quantas linhas há em `carga_log`? | |

**Nomes (se dupla):**

| Nome |
|------|
| |
| |

**Por que a data `2026-03-05` não ficou na tabela?**

> 

---

## Atividade 4 — Associação: situação × conceito (individual)

**Tempo sugerido:** 10 minutos  
**Objetivo:** Fixar chave, rejeição, duplicidade, conexão, commit e registro.

**Instrução:** Para cada item, marque **uma** letra (A–H).

**Opções:**

- **A)** Chave primária  
- **B)** Linha rejeitada pelo contrato  
- **C)** Linha ignorada porque a chave já existe  
- **D)** Conexão Python–SGBD  
- **E)** Conferência por SQL  
- **F)** Registro da carga (`carga_log`)  
- **G)** `commit` / `rollback`  
- **H)** Destino NoSQL (ainda não é esta aula)  

| # | Situação | Letra |
|---|----------|-------|
| 1 | O segundo `INSERT` do `id` 99 falha, ou o script deixa de enviá-lo. | |
| 2 | A linha da Bia tem `data-invalida` e não entra em `agenda`. | |
| 3 | O `id` 2 válido repete no arquivo; a primeira data permanece. | |
| 4 | `psycopg2.connect` ou `pymysql.connect` abre a sessão. | |
| 5 | `SELECT id, nome FROM agenda ORDER BY id` mostra quem ficou. | |
| 6 | Uma linha nova guarda lidos, gravados, rejeitados e ignorados. | |
| 7 | Sem confirmar a transação, a outra sessão vê a tabela vazia. | |
| 8 | O colega quer gravar o JSON solto numa coleção do MongoDB. | |

---

## Atividade 5 — Contagem por cidade (opcional)

**Tempo sugerido:** 10 minutos  
**Objetivo:** Usar o SQL da conferência para ler o que a carga produziu.

```sql
SELECT cidade, COUNT(*) AS quantidade
FROM agenda
GROUP BY cidade
ORDER BY cidade;
```

**a)** Preencha o resultado:

| cidade | quantidade |
|--------|------------|
| | |
| | |
| | |

**b)** Goiânia está no CSV e some desta consulta. Quais `id` de Goiânia foram rejeitados, e por quê?

> 

---

## Para o professor — Gabarito e orientações

### Preparo do laboratório

- Criar o banco `ingestao` e um usuário da turma antes da aula. Entregar host, porta, usuário e senha no quadro.
- PostgreSQL: porta usual `5432`, pacote `psycopg2-binary`.
- MariaDB/MySQL: porta usual `3306`, pacote `pymysql`, `charset="utf8mb4"`.
- Se a Atividade 2 deixar o `id` 99, a Atividade 3 precisa de `DELETE` antes. O gabarito assume `agenda` e `carga_log` vazios no início da entrega.

### Atividade 2

| Item | Resposta |
|------|----------|
| b | A linha aparece **depois** do `commit`. Sem `commit`, outra sessão não a vê |
| c | Erro de chave duplicada (`duplicate key` / `Duplicate entry` para a chave primária) |
| d | **0**, se o único registro era o 99 |

### Atividade 3 — Contagens

Ordem do arquivo, primeira execução, tabela vazia:

| Classe | Linhas | Motivo |
|--------|--------|--------|
| Rejeitadas | `id` 1, `id` 1 de novo, `id` 3 | `ok`, `ok`, data inválida |
| Gravadas | `id` 2, 4 e 5 | primeiro `id` válido |
| Ignorada | segundo `id` 2 (`2026-03-05`) | chave já inserida nesta mesma execução |

| Execução | lidos | gravados | rejeitados | ignorados | linhas em `agenda` |
|----------|-------|----------|------------|-----------|--------------------|
| 1ª | 7 | 3 | 3 | 1 | 3 |
| 2ª | 7 | 0 | 3 | 4 | 3 |

Na segunda execução, os `id` 2, 4 e 5 já estão na tabela: somem 3 aos ignorados (1+3=4). Os três rejeitados continuam rejeitados. `carga_log` fica com **2** linhas e `status` sucesso. A data do `id` 2 permanece **2026-03-02**.

Cidades na agenda: Anápolis (Caio), Aparecida de Goiânia (Davi), Luziânia (Eva).

Aceitar a entrega se a soma `gravados + rejeitados + ignorados` for 7 nas duas linhas do log e se a segunda não aumentar o `COUNT(*)`.

### Atividade 4 — Gabarito sugerido

| # | Resposta | Justificativa breve |
|---|----------|---------------------|
| 1 | **A** | A chave primária impede outro `id` 99 |
| 2 | **B** | A data não cumpre o contrato; o `INSERT` não é enviado |
| 3 | **C** | A chave válida já ocupou a tabela |
| 4 | **D** | Abertura da sessão com o conector |
| 5 | **E** | A conferência é a consulta |
| 6 | **F** | Metadado do lote em `carga_log` |
| 7 | **G** | Efeito do `commit` entre sessões |
| 8 | **H** | Documento NoSQL é a aula seguinte |

### Atividade 5 — Orientações

| cidade | quantidade |
|--------|------------|
| Anápolis | 1 |
| Aparecida de Goiânia | 1 |
| Luziânia | 1 |

Goiânia sai porque o `id` 1 tem `status` `ok` e o `id` 3 tem `atualizado_em` ilegível. As duas linhas da Ana ainda são duplicadas entre si.

### Critérios rápidos da prática

| Critério | Indicador |
|----------|-----------|
| Conexão | Checklist com `SELECT 1` ok |
| Chave | Segunda execução não duplica linha em `agenda` |
| Contrato | `ok` e `data-invalida` ficam de fora |
| Registro | Duas linhas em `carga_log`, com a soma fechando em 7 |
| Conferência | `SELECT` colado ou transcrito no formulário |

---

## Referências

- Plano de Ensino — Ingestão de Dados (Escola do Futuro)
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL Documentation.* Disponível em: https://www.postgresql.org/docs/. Acesso em: 23 nov. 2026.
- MARIADB FOUNDATION. *MariaDB Server Documentation.* Disponível em: https://mariadb.com/kb/en/documentation/. Acesso em: 23 nov. 2026.
- PANDAS DEVELOPMENT TEAM. *pandas documentation.* Disponível em: https://pandas.pydata.org/docs/. Acesso em: 23 nov. 2026.

---

**UFG · SECTI · GOIÁS — O ESTADO QUE DÁ CERTO**
