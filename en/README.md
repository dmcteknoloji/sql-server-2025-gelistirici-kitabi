# Preface

When SQL Server 2025 shipped, what I most wanted to know was what actually changes in a developer's day behind the marketing headlines. Having lived with SQL Server for years, I know that "a new version is out" usually means "a few new flags, a few gotchas, and a lot of fine detail."

I wrote this book to live through that fine detail once, myself, and write it down. I ran nearly every example on a live SQL Server 2025 instance and marked, one by one, the places where the docs and the build diverge, or where a feature behaves differently on the box product versus the cloud. My goal is that you don't fall into the same traps after me.

This is not a DBA handbook; it is written from the perspective of **an engineer who builds applications**. You can read it front to back or jump to the chapter you need; each one stands on its own. Every example is runnable in the repository and is automatically re-verified on a real SQL Server 2025 on every push.

Enjoy the read.

Çağlar Özenç

# Part I · Foundations

*Set up the environment in 60 seconds, turn on the preview flags, and see how to read this book.*

# 1. Introduction: who this book is for

This ebook is written for **software developers, software specialists and SQL developers**. The goal is to explain SQL Server 2025 not from a DBA's angle but from the perspective of **an engineer who builds applications**: the new T-SQL capabilities, the features that turn the database into an AI application platform, and how to use them from .NET / EF Core / Python code.

**Nearly every example in this book was executed on a real SQL Server 2025 instance and is shown with its output.** The version used:

```out
Microsoft SQL Server 2025 (RTM-CU7) - 17.0.4065.4 (X64)
Enterprise Developer Edition (64-bit) on Linux (Ubuntu 24.04)
```

> **Version note:** The outputs were taken on the RTM-CU7 build above. Preview status and some behavior change with cumulative updates (CU). The clearest example is fuzzy matching: it needs `PREVIEW_FEATURES = ON` on RTM, CU7 and CU8, it became generally available in CU11 according to the Microsoft release notes, and its results changed as well (see section 4.4).

> **Why real output?** The syntax of preview features can diverge between the docs and a given build. By validating every example on a live engine, this book eliminates the "the docs said so but it didn't work" trap. Wherever the box product diverges from Azure SQL / Fabric, the difference is called out explicitly.

## 1.1 What changed: the 30-second summary

SQL Server 2025 (version **17.x**) is the broadest engine release since 2016. From a developer's point of view, the highlights are:

- **Built-in vector type and vector search**: for RAG / semantic search, with no separate vector database.
- **A real `json` data type**: the era of storing JSON inside `nvarchar(max)` is over.
- **RegEx inside the language**: pattern matching, extraction and validation without CLR.
- **Application integration**: REST calls from T-SQL, automatic REST/GraphQL (Data API Builder), an MCP server for AI agents, change streaming to Event Hubs (CES).
- **Concurrency**: Optimized Locking radically reduces blocking and lock memory.
- **Free developer editions**: Standard Developer and Enterprise Developer.

![Figure 1: The database is now an AI application platform](../assets/en/fig-platform.png)

## 1.2 Set up the environment in 60 seconds with Docker

The flow I used to set up my lab; the same one works for you. The container publishes no host port, so it cannot clash with something already listening on 1433. First put your password into an environment variable (upper case, lower case, digit and symbol, at least 8 characters), then start the container:

```bash
read -rsp "SA password: " SA_PASSWORD; export SA_PASSWORD; echo

docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=$SA_PASSWORD" \
  -e "MSSQL_PID=Developer" --name sqldev2025 -d \
  mcr.microsoft.com/mssql/server:2025-latest
```

The server does not accept connections the moment the container starts. Poll with `SELECT 1` and continue once it is ready (up to 150 seconds):

```bash
ready=0
for i in $(seq 1 30); do
  if docker exec sqldev2025 /opt/mssql-tools18/bin/sqlcmd \
       -S localhost -U sa -P "$SA_PASSWORD" -C -No -b -Q "SELECT 1" >/dev/null 2>&1; then
    ready=1; break
  fi
  sleep 5
done
[ "$ready" = 1 ] && echo "SQL Server ready" \
  || echo "ERROR: not ready in 150 s. See: docker logs sqldev2025"
```

To connect, use `sqlcmd` (18+), **SSMS 21**, the **VS Code mssql extension** or Azure Data Studio. A quick test from inside the container (`-b` makes `sqlcmd` exit non-zero on a SQL error, and there is no `-it`, so it also works in scripts and CI):

```bash
docker exec sqldev2025 /opt/mssql-tools18/bin/sqlcmd \
  -S localhost -U sa -P "$SA_PASSWORD" -C -No -b -Q "SELECT @@VERSION"
```

If you need to connect from the host (.NET samples, SSMS), start the container with `-p 14330:1433` added to the `docker run` command. Pick a free port instead of 1433 and write `Server=localhost,14330` in the connection string.

> **Note:** `-C -No` = trust the server certificate + do not force encryption. In production use a valid certificate; SQL Server 2025 supports **TLS 1.3 + TDS 8.0** on the wire.

## 1.3 Enable preview features and the compatibility level

Some features (vector index, CES, etc.) require a **database-scoped preview flag**. Fuzzy matching is in that group up to CU11 and needs no flag from CU11 on (see section 4.4). In addition, some new functions need **compatibility level 170** (such as `AI_GENERATE_CHUNKS`).

```sql
CREATE DATABASE DevBook;
ALTER DATABASE DevBook SET COMPATIBILITY_LEVEL = 170;
GO
USE DevBook;
GO
-- Enable preview features (persisted on the database)
ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON;
GO
```

> **Note:** `PREVIEW_FEATURES` is a database-scoped setting and the command applies to the database you are connected to. If you skip `USE DevBook`, the setting stays off (`0`) in the database you just created and is switched on in whichever lab database you happen to be in. Run in `master`, the engine rejects it with `Msg 12122`.

The check shows both the database name and the value:

```sql
SELECT DB_NAME() AS db, name, value
FROM sys.database_scoped_configurations WHERE name = 'PREVIEW_FEATURES';
```

```out
db       name              value
-------  ----------------  -----
DevBook  PREVIEW_FEATURES  1
```

---

# Part II · AI and New Data Types

*Vector search, native JSON and RegEx inside the language. In this part the data itself changes: the database now stores embeddings, holds documents and matches patterns.*

# 2. AI and Vector Search

This is the headline of the release. SQL Server 2025 **stores, indexes and searches embeddings**; it can even **generate embeddings** from within T-SQL. You can build a RAG (retrieval-augmented generation) pipeline inside the database itself.

## 2.1 The `vector` data type and vector functions

`vector(n)` stores a fixed-length numeric array; it is kept in an optimized binary format but exposed like a JSON array. Each element uses single (4-byte, float32) precision.

```02-vector-funcs.sql
DECLARE @a vector(3) = '[1,2,3]', @b vector(3) = '[2,3,4]';
SELECT VECTOR_DISTANCE('cosine', @a, @b)     AS cosine_dist,
       VECTOR_DISTANCE('euclidean', @a, @b)  AS euclid_dist,
       VECTOR_NORM(@a, 'norm2')              AS l2norm,
       CAST(VECTOR_NORMALIZE(@a, 'norm2') AS varchar(64)) AS normalized;
```

```out
cosine_dist            euclid_dist          l2norm              normalized
---------------------  -------------------  ------------------  -------------------------------------------------
7.4167251586914062E-3  1.7320507764816284   3.7416573867739413  [2.6726124e-001,5.3452247e-001,8.0178368e-001]
```

`VECTOR_DISTANCE` supports three metrics: `'cosine'`, `'euclidean'`, `'dot'`. You read a vector's properties with `VECTORPROPERTY`:

```sql
DECLARE @a vector(3) = '[1,2,3]';
SELECT VECTORPROPERTY(@a,'Dimensions') AS dims, VECTORPROPERTY(@a,'BaseType') AS basetype;
```

```out
dims  basetype
----  --------
3     float32
```

## 2.2 Exact (kNN) search: the safe path that works everywhere

Finding nearest neighbors needs no index: `VECTOR_DISTANCE` + `ORDER BY` performs an **exact (kNN)** search. It works on small-medium sets and on every edition (box + Azure + Fabric).

**Prepare the sample table first.** The queries in this section and the next use the `dbo.Articles` table. The script below creates 100 articles. The vectors are generated with `SIN` and `COS`, so each one points in a different direction and the values are the same on every run. If you followed section 1.3, `DevBook` is ready and the script runs in that database. It can be run again safely.

```02-articles-table.sql
USE DevBook;
GO
SET QUOTED_IDENTIFIER ON;
DROP TABLE IF EXISTS dbo.Articles;
GO
CREATE TABLE dbo.Articles (id int PRIMARY KEY, title nvarchar(100), embedding vector(5));
INSERT dbo.Articles (id, title, embedding)
SELECT value, 'Article ' || value,
       CAST(JSON_ARRAY(ROUND(SIN(value*0.7),4), ROUND(COS(value*0.7),4), ROUND(SIN(value*1.3),4),
                       ROUND(COS(value*1.9),4), ROUND(SIN(value*2.3+1),4)) AS vector(5))
FROM GENERATE_SERIES(1, 100);
```

I pass the vector of article 42 itself as the query vector, so the expected result is known in advance: the article itself comes first with a cosine distance of zero (`0` means the same direction, `2` the opposite direction). The next two rows come from the data, here articles 95 and 24.

```03-exact-knn.sql
DECLARE @qv vector(5) = (SELECT embedding FROM dbo.Articles WHERE id = 42);
SELECT TOP (3) id, title, VECTOR_DISTANCE('cosine', embedding, @qv) AS dist
FROM dbo.Articles
ORDER BY dist;
```

```out
id  title       dist
--  ----------  --------------------
42  Article 42  0.0
95  Article 95  0.10849761962890625
24  Article 24  0.15872138738632202
```

> **Equal distances:** When two rows have the same distance, `ORDER BY dist` does not guarantee which comes first. If the result must be identical on every run, write `ORDER BY dist, id`. The data can set a trap too. If every vector points in the same direction (for example each row is `value * [0.01, 0.02, 0.03, 0.04, 0.05]`), all cosine distances are equal and the ordering tells you nothing. That is why the sample vectors point in different directions.

**Field example: similar support tickets.** When a new support ticket arrives, finding similar tickets resolved in the past shortens resolution time. You keep each ticket's embedding in a `vector` column, embed the incoming ticket with the same model, and pull the nearest neighbors:

```field-tickets.sql
CREATE TABLE dbo.Tickets (id int PRIMARY KEY, subject nvarchar(60), v vector(3));
INSERT dbo.Tickets VALUES
 (1,'Query runs very slowly','[0.90,0.10,0.05]'),
 (2,'App cannot connect to the database','[0.10,0.90,0.10]'),
 (3,'Report screen opens late','[0.82,0.18,0.08]'),
 (4,'Nightly backup failed','[0.08,0.12,0.90]');

-- New ticket is performance-themed; the 2 most similar past tickets
DECLARE @new vector(3) = '[0.88,0.12,0.06]';
SELECT TOP 2 id, subject, ROUND(VECTOR_DISTANCE('cosine', v, @new), 4) AS distance
FROM dbo.Tickets ORDER BY distance;
```

```out
id  subject                   distance
--  ------------------------  --------
1   Query runs very slowly    0.0004
3   Report screen opens late  0.0036
```

The performance-themed ticket returned the two performance tickets, not the connection or backup ones. In reality you use `vector(384)`/`vector(1536)` from an embedding model instead of `vector(3)` (see Chapter 11.4).

## 2.3 Approximate (ANN) search: the DiskANN vector index

On millions of rows an exact scan is expensive. A **DiskANN**-based vector index makes it scalable with approximate nearest neighbor (ANN) search.

![Figure 2: Exact (kNN) compares against every row; DiskANN (ANN) hops across a graph with far fewer comparisons](../assets/en/fig-ann.png)

While trying it I hit four practical traps, in order:

**Trap 1, the preview flag.** The vector index + `VECTOR_SEARCH` is in preview on the box product: `PREVIEW_FEATURES = ON` is required (not needed on Azure SQL DB / Fabric SQL).

**Trap 2, `SET QUOTED_IDENTIFIER ON`.** If this option is off, index creation fails with **Msg 1934** (it is off by default in sqlcmd; on in SSMS):

```out real error: with QUOTED_IDENTIFIER off
Msg 1934, Level 16: CREATE VECTOR INDEX failed because the following SET
options have incorrect settings: 'QUOTED_IDENTIFIER'.
```

The correct setup. We created the table in section 2.2 (a vector index needs at least 100 rows in the table, and it has 100), so here we only add the index:

```04-vector-index.sql
SET QUOTED_IDENTIFIER ON;
GO
CREATE VECTOR INDEX vec_idx ON dbo.Articles(embedding)
WITH (METRIC = 'cosine', TYPE = 'diskann');
GO
SELECT name, type_desc FROM sys.vector_indexes;
```

```out
name     type_desc
-------  ---------
vec_idx  VECTOR
```

**Trap 3, the syntax is `TOP_N` on the box, `WITH APPROXIMATE` on Azure/Fabric.** This was the most important thing I found. The newer `SELECT TOP (N) WITH APPROXIMATE` syntax is for **"latest version indexes"** and currently exists **only on Azure SQL Database and Fabric SQL**. On the SQL Server 2025 box product (CU7), trying it gives:

```out real error: WITH APPROXIMATE on the box product
Msg 102, Level 15: Incorrect syntax near 'APPROXIMATE'.
```

On the box product you call **the `VECTOR_SEARCH` function with the `TOP_N` parameter**.

**Trap 4, the alias rule.** You reference table columns with the **table alias** (`t`) and the produced `distance` column with the **result alias** (`s`); mixing them yields "Invalid column name".

```05-vector-search-box.sql
SET QUOTED_IDENTIFIER ON;
DECLARE @qv vector(5) = (SELECT embedding FROM dbo.Articles WHERE id = 42);

SELECT t.id, t.title, s.distance
FROM VECTOR_SEARCH(
        TABLE      = dbo.Articles AS t,   -- table alias: t
        COLUMN     = embedding,
        SIMILAR_TO = @qv,
        METRIC     = 'cosine',
        TOP_N      = 3) AS s              -- result alias: s
ORDER BY s.distance;
```

```out
id  title       distance
--  ----------  --------------------
42  Article 42  0.0
95  Article 95  0.10849761962890625
24  Article 24  0.15872138738632202
```

On this small, evenly spread data set the approximate search returned the same three articles in the same order as the exact search in section 2.2. That is not a guarantee. On millions of rows ANN can miss some true neighbors, so for an important query compare the result with an exact search on a sample.

> **On Azure SQL DB / Fabric SQL** the same query with a "latest version" index is written with `TOP (N) WITH APPROXIMATE` instead of `TOP_N`, and `ORDER BY` must be `distance` ASC only: `SELECT TOP (3) WITH APPROXIMATE t.id, s.distance FROM VECTOR_SEARCH(TABLE = ... AS t, COLUMN = ..., SIMILAR_TO = @qv, METRIC = 'cosine') AS s ORDER BY s.distance;`. Latest-version indexes also bring **full DML** (INSERT/UPDATE/DELETE) and **iterative filtering** (WHERE applied during the search); earlier indexes made the table read-only and applied filters after the search.

![Figure 3: The same `VECTOR_SEARCH`: `TOP_N` on the box, `TOP (N) WITH APPROXIMATE` on Azure SQL/Fabric](../assets/en/fig-boxcloud.png)

## 2.4 Generate embeddings inside the database

`CREATE EXTERNAL MODEL` defines an AI inference endpoint (Azure OpenAI, OpenAI, Ollama, ONNX Runtime) as a database object; `AI_GENERATE_EMBEDDINGS` generates embeddings with that model. With Managed Identity you authenticate **without storing any key**.

```06-external-model.sql
-- Prerequisite: enable outbound REST calls (on by default on Azure SQL DB / Fabric)
EXEC sp_configure 'external rest endpoint enabled', 1; RECONFIGURE WITH OVERRIDE;

-- Managed-Identity-based credential (the secret field is required)
CREATE DATABASE SCOPED CREDENTIAL [https://my-aoai.cognitiveservices.azure.com/]
    WITH IDENTITY = 'Managed Identity',
         secret   = '{"resourceid":"https://cognitiveservices.azure.com"}';

CREATE EXTERNAL MODEL AzureEmbed WITH (
    LOCATION   = 'https://my-aoai.cognitiveservices.azure.com/openai/deployments/text-embedding-3-small/embeddings?api-version=2024-02-01',
    API_FORMAT = 'Azure OpenAI',
    MODEL_TYPE = EMBEDDINGS,
    MODEL      = 'text-embedding-3-small',
    CREDENTIAL = [https://my-aoai.cognitiveservices.azure.com/]);
```

> **Note:** The credential name must exactly match the `LOCATION` protocol + host. The only valid `MODEL_TYPE` today is `EMBEDDINGS`. Accepted `API_FORMAT` values: `Azure OpenAI`, `OpenAI`, `Ollama`, `ONNX Runtime` (with ONNX you can run locally, offline).

> **HTTPS is required (verified live):** The engine only allows **HTTPS/TLS** endpoints. When I pointed it at an HTTP Ollama endpoint, it was rejected outright:
>
> `Msg 31610 … Accessing the external endpoint is only allowed via HTTPS.`
>
> If you use a local model (Ollama/ONNX), put the endpoint behind **TLS with a valid/trusted certificate**; in practice most teams point `LOCATION` directly at **Azure OpenAI**.

### Live verification: generating embeddings inside the engine

I ran `AI_GENERATE_EMBEDDINGS` **in two end-to-end scenarios myself.** In both, the engine generated the embedding itself and wrote it into a `vector` column, then embedded the question with the same model and searched with `VECTOR_DISTANCE`.

**A) Azure OpenAI (the production path).** `text-embedding-3-small` (1536 dims), authenticated with `HTTPEndpointHeaders` (api-key):

```29-aoai-embed.sql
CREATE TABLE dbo.Kb (id int IDENTITY PRIMARY KEY, chunk nvarchar(200), emb vector(1536));
INSERT dbo.Kb (chunk, emb)
SELECT c.chunk, AI_GENERATE_EMBEDDINGS(c.chunk USE MODEL AzureEmbed)
FROM (VALUES (N'SQL Server 2025 offers a built-in vector type and DiskANN index for semantic search.'),
             (N'The native JSON type stores documents in a binary format.'),
             (N'Regular expressions provide pattern matching without CLR.')) c(chunk);

DECLARE @q vector(1536) = AI_GENERATE_EMBEDDINGS(N'how do I search text by meaning?' USE MODEL AzureEmbed);
SELECT TOP 2 id, LEFT(chunk,52) AS chunk, ROUND(VECTOR_DISTANCE('cosine', emb, @q), 4) AS dist
FROM dbo.Kb ORDER BY dist;
```

```out
id  chunk                                                 dist
--  ----------------------------------------------------  ------
1   SQL Server 2025 offers a built-in vector type and Di  0.7059
3   Regular expressions provide pattern matching without  0.8240
```

**B) A local model (Ollama), from inside the engine.** If you want to keep the model on your machine, one detail matters: SQL Server only allows a **trusted** HTTPS endpoint and **does not accept a self-signed certificate.** I tested this in detail: even when the container's OS trusts the cert (OpenSSL verification OK), the engine's REST client does not, and it returns `0x80070008` without ever sending the request. The fix: run Ollama on your machine and put a **trusted-certificate tunnel** (for example the free `cloudflared`) in front of it. The model stays entirely local; SQL only sees the tunnel's trusted certificate:

```30-local-ollama-embed.sql
-- In a terminal: ollama serve   +   cloudflared tunnel --url http://localhost:11434
CREATE EXTERNAL MODEL LocalOllama WITH (
  LOCATION = 'https://<tunnel-name>.trycloudflare.com/api/embed',
  API_FORMAT = 'Ollama', MODEL_TYPE = EMBEDDINGS, MODEL = 'all-minilm');

DECLARE @q vector(384) = AI_GENERATE_EMBEDDINGS(N'how do I find similar text by meaning?' USE MODEL LocalOllama);
SELECT TOP 2 id, LEFT(chunk,46) AS chunk, ROUND(VECTOR_DISTANCE('cosine', emb, @q), 4) AS dist
FROM dbo.KbLocal ORDER BY dist;
```

```out
id  chunk                                            dist
--  -----------------------------------------------  ------
1   SQL Server 2025 has a built-in vector type and   0.6912
3   Regular expressions match patterns without CLR   0.7352
```

In both scenarios the engine generated the embedding itself and the semantic search ran on the local SQL Server 2025. The only extra component the local path needs is a trusted-certificate tunnel, because SQL does not accept a self-signed one. (The demo in Chapter 11.4, by contrast, generates embeddings on the client side and loads them, so it needs no tunnel at all.)

## 2.5 Chunk text: `AI_GENERATE_CHUNKS`

For RAG you must split long text into model-sized chunks. `AI_GENERATE_CHUNKS` does this and is a **table-valued function**, used with `CROSS APPLY`, returning `chunk`, `chunk_order`, `chunk_offset`, `chunk_length` columns. It **requires no external endpoint**, so the output below is real:

```07-chunks.sql
SELECT c.chunk, c.chunk_order, c.chunk_length
FROM (VALUES (N'SQL Server 2025 brings built-in vector and JSON for developers.')) d(t)
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.t, CHUNK_TYPE = FIXED, CHUNK_SIZE = 25, OVERLAP = 0) AS c;
```

```out
chunk                       chunk_order  chunk_length
--------------------------  -----------  ------------
SQL Server 2025 brings bu   1            25
ilt-in vector and JSON fo   2            25
r developers.               3            13
```

With `OVERLAP` (a percentage 0-50) you overlap consecutive chunks to improve retrieval accuracy. The full RAG flow: `AI_GENERATE_CHUNKS` → `AI_GENERATE_EMBEDDINGS` → `INSERT` into a `vector(1536)` column → `VECTOR_DISTANCE`/`VECTOR_SEARCH` against the query vector.

![Figure 4: The end-to-end RAG pipeline, entirely inside the database](../assets/en/fig-rag.png)

## 2.6 Application side: .NET and EF Core

Native vectors travel over TDS with **`Microsoft.Data.SqlClient` 6.1.0+**; the `SqlVector<float>` type was added. **.NET 10** adds the `SqlDbType.Vector` enumeration. For older clients, SQL Server exposes vectors as `varchar(max)` to preserve backward compatibility.

**EF Core 10** fully supports vectors and `VECTOR_DISTANCE` (only on SQL Server 2025+):

```08-efcore.cs
public class Article
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    [Column(TypeName = "vector(1536)")]
    public SqlVector<float> Embedding { get; set; }
}
```

You run semantic search over LINQ with `EF.Functions.VectorDistance(...)`; the full connection string, query and Python examples are in **Chapter 8**.

> **Note:** Starting with EF Core 11, vector properties are **not loaded by default** in a query because they are large, you select them explicitly when needed. With Dapper too, `SqlVector<float>` binds directly as a parameter.

## 2.7 Exact or ANN?: a live measurement

Decisions need real numbers. I ran the same query 5 times each, exact (no index) and DiskANN ANN (`VECTOR_SEARCH`), over a **100,000-row, 16-dimension** table (warm cache):

![Figure 5: Exact kNN ~13 ms, DiskANN ANN ~5 ms (100,000 rows, 16 dims; my own measurement)](../assets/en/fig-perf.png)

- **Exact (kNN):** ~11-14 ms (median ~13 ms). Every query compares against all rows: O(n).
- **ANN (DiskANN):** ~4-5 ms (some warm calls <1 ms). It hops across a graph.

At this scale ANN is **~3× faster**; the real payoff grows **with row count and dimensionality** (with millions of rows at 768/1536 dims the gap becomes far larger). **Rule of thumb:** up to a few hundred thousand rows and modest latency needs, exact is enough and simpler; beyond that, move to a DiskANN index. ANN is *approximate*, if you need 100% precision, use exact.

> **Box-product note:** This ANN measurement used the box-product `VECTOR_SEARCH ... TOP_N` syntax; it needs `PREVIEW_FEATURES = ON` and `SET QUOTED_IDENTIFIER ON` (see Chapter 10, Troubleshooting).

---

# 3. Native JSON

There is now a real `json` data type: stored in binary, indexable, up to 2 GB per document. Read performance improves markedly over storing JSON inside `nvarchar(max)`, and the schema is validated by the engine.

## 3.1 Create and query a `json` column

```09-json-table.sql
CREATE TABLE dbo.Orders (Id int IDENTITY PRIMARY KEY, Doc json);
INSERT dbo.Orders (Doc) VALUES
 (N'{"customer":"Ada","total":1290.50,"items":["ssd","ram"],"paid":true}'),
 (N'{"customer":"Linus","total":540.00,"items":["kbd"],"paid":false}');

SELECT Id,
       JSON_VALUE(Doc, '$.customer')                       AS customer,
       CAST(JSON_VALUE(Doc, '$.total') AS decimal(10,2))   AS total,
       JSON_QUERY(Doc, '$.items')                          AS items,
       ISJSON(Doc)                                         AS is_valid
FROM dbo.Orders;
```

```out
Id  customer  total    items           is_valid
--  --------  -------  --------------  --------
1   Ada       1290.50  ["ssd","ram"]   1
2   Linus     540.00   ["kbd"]         1
```

`JSON_VALUE` returns a scalar value, `JSON_QUERY` an object/array. `ISJSON` tests whether a text is valid JSON.

## 3.2 Update a document: `JSON_MODIFY`

```10-json-modify.sql
UPDATE dbo.Orders SET Doc = JSON_MODIFY(Doc, '$.paid', 'true') WHERE Id = 2;
SELECT Id, JSON_VALUE(Doc, '$.paid') AS paid FROM dbo.Orders WHERE Id = 2;
```

```out
Id  paid
--  ----
2   true
```

> **Nuance:** If the value argument of `JSON_MODIFY` is a T-SQL string, it is written to JSON as a **string**: `JSON_MODIFY(Doc,'$.paid','true')` → `{"paid":"true"}`. For a real JSON boolean, pass the value with the right type: `JSON_MODIFY(Doc,'$.paid', CAST(1 AS bit))` → `{"paid":true}` (verified live).

## 3.3 Aggregate rows into JSON: `JSON_ARRAYAGG` / `JSON_OBJECTAGG`

The two new first-class aggregates of 2025 put an end to string-concatenation tricks:

```11-json-agg.sql
SELECT JSON_ARRAYAGG(JSON_VALUE(Doc,'$.customer')) AS customers,
       JSON_OBJECTAGG(JSON_VALUE(Doc,'$.customer')
                      : CAST(JSON_VALUE(Doc,'$.total') AS decimal(10,2))) AS totals
FROM dbo.Orders;
```

```out
customers          totals
-----------------  ------------------------------
["Ada","Linus"]    {"Ada":1290.50,"Linus":540.00}
```

## 3.4 Expand a JSON array into rows: `OPENJSON`

```12-openjson.sql
SELECT o.Id, j.[value] AS item
FROM dbo.Orders o CROSS APPLY OPENJSON(o.Doc, '$.items') j;
```

```out
Id  item
--  ----
1   ssd
1   ram
2   kbd
```

**Field example: orders that contain a specific product.** To search for a value inside a `json` array, use `OPENJSON` in a subquery; no separate search service needed:

```field-json.sql
SELECT Id, JSON_VALUE(Doc, '$.customer') AS customer
FROM dbo.Orders
WHERE 'ssd' IN (SELECT value FROM OPENJSON(Doc, '$.items'));
```

```out
Id  customer
--  --------
1   Ada
```

---

# 4. Regular Expressions and String Functions

Regex inside the language, without CLR, has finally arrived. You can push most of the validation/cleaning logic from the application layer down into the engine.

## 4.1 Extract, replace, count

```13-regex.sql
SELECT REGEXP_REPLACE('  too   much    space ', '\s+', ' ')    AS normalized,
       REGEXP_SUBSTR('SKU: ABC-12345 stock', '[A-Z]{3}-\d{5}') AS sku,
       REGEXP_COUNT('a1b2c3d4', '\d')                          AS digit_count,
       REGEXP_INSTR('order-2026', '\d{4}')                     AS year_pos;
```

```out
normalized       sku        digit_count  year_pos
---------------  ---------  -----------  --------
 too much space  ABC-12345  4            7
```

The full set: `REGEXP_LIKE`, `REGEXP_REPLACE`, `REGEXP_SUBSTR`, `REGEXP_INSTR`, `REGEXP_COUNT`, `REGEXP_MATCHES`, `REGEXP_SPLIT_TO_TABLE`.

## 4.2 A critical nuance: `REGEXP_LIKE` is a PREDICATE

The most important developer detail I found: `REGEXP_LIKE` is a **search predicate**, used inside `WHERE`, `CASE`, `CHECK`. You cannot select it directly like `SELECT ... AS ok`, nor compare it with `= 0`. This is wrong:

```out real error: predicate used as if it were a scalar
Msg 102, Level 15: Incorrect syntax near '='.   -- WHERE REGEXP_LIKE(...) = 0  IS WRONG
```

Correct usage, find invalid emails with `NOT`:

```14-regex-predicate.sql
SELECT email
FROM (VALUES ('valid@x.com'), ('invalid@@')) c(email)
WHERE NOT REGEXP_LIKE(email, '^[\w.+-]+@[\w-]+\.[\w.-]+$');
```

```out
email
----------
invalid@@
```

If you want a scalar result, wrap it in `CASE`:

```sql
SELECT email,
       CASE WHEN REGEXP_LIKE(email,'^[\w.+-]+@[\w-]+\.[\w.-]+$') THEN 'valid' ELSE 'INVALID' END AS status
FROM (VALUES ('ada@dmc.com.tr'),('bad@@x'),('linus@kernel.org')) c(email);
```

```out
email             status
----------------  ------
ada@dmc.com.tr    valid
bad@@x            INVALID
linus@kernel.org  valid
```

**Field example: validating a Turkish phone number and IBAN.** You validate form data at the engine level, without trusting the application:

```field-regex.sql
SELECT val,
  CASE WHEN REGEXP_LIKE(val, '^\+90 ?\d{3} ?\d{3} ?\d{2} ?\d{2}$') THEN 'phone OK'
       WHEN REGEXP_LIKE(val, '^TR\d{24}$')                        THEN 'IBAN OK'
       ELSE 'invalid' END AS result
FROM (VALUES ('+90 212 945 61 66'), ('TR330006100519786457841326'), ('broken-data')) v(val);
```

```out
val                          result
---------------------------  --------
+90 212 945 61 66            phone OK
TR330006100519786457841326   IBAN OK
broken-data                  invalid
```

## 4.3 Split into a table by pattern

```15-regex-split.sql
SELECT value FROM REGEXP_SPLIT_TO_TABLE('sql,server;2025|dev', '[,;|]');
```

```out
value
------
sql
server
2025
dev
```

## 4.4 Fuzzy (approximate) string matching

Suppose the same customer is written differently in two systems: `Istanbul` in one and `Istambul` in the other. `=` does not match them and `LIKE` does not help. In record matching you need a measure that can say "these are probably the same city". The fuzzy functions give you that measure.

The query below compares three pairs: two typos (`Istanbul`/`Istambul` and `Ankara`/`Ankraa`) and two genuinely different cities (`Istanbul`/`Ankara`).

```16-fuzzy.sql
SELECT a, b,
       EDIT_DISTANCE(a, b)            AS edit_dist,
       EDIT_DISTANCE_SIMILARITY(a, b) AS edit_sim,
       JARO_WINKLER_SIMILARITY(a, b)  AS jw_sim
FROM (VALUES (N'Istanbul' COLLATE Latin1_General_100_CI_AS, N'Istambul' COLLATE Latin1_General_100_CI_AS),
             (N'Ankara'   COLLATE Latin1_General_100_CI_AS, N'Ankraa'   COLLATE Latin1_General_100_CI_AS),
             (N'Istanbul' COLLATE Latin1_General_100_CI_AS, N'Ankara'   COLLATE Latin1_General_100_CI_AS)) AS p(a, b);
```

**CU11 (17.0.5065.9), `PREVIEW_FEATURES` off, compatibility level 170:**

```out
a         b         edit_dist  edit_sim  jw_sim
--------  --------  ---------  --------  ------
Istanbul  Istambul  1          88        95
Ankara    Ankraa    1          83        96
Istanbul  Ankara    7          13        53
```

**CU8 (17.0.4075.5), `PREVIEW_FEATURES = ON`, compatibility level 170:**

```out
a         b         edit_dist  edit_sim  jw_sim
--------  --------  ---------  --------  ------
Istanbul  Istambul  1          88        95
Ankara    Ankraa    2          67        96
Istanbul  Ankara    7          13        36
```

Read the columns one at a time:

- `edit_dist` is the number of edits needed to turn one string into the other (insert, delete, substitute, and on CU11 also transpose). A small number means close.
- `edit_sim` is the same measure as a similarity from 0 to 100, where 100 means identical.
- `jw_sim` is the Jaro-Winkler similarity (0 to 100). It gives extra weight to strings that share their first letters, which suits short first and last names.

The decision: `Istanbul`/`Istambul` with one edit and a score of 88 looks like a typo of the same city. `Istanbul`/`Ankara` with seven edits and a score of 13 is a different city. The threshold (for example 80 and above) is tuned by trying it on your own data. Send high-scoring pairs to a human for approval instead of merging automatically.

**Differences by build.** The Microsoft release notes say the fuzzy functions became generally available in CU11. I measured this on two engines:

| | RTM, CU7, CU8 | CU11 and later |
|---|---|---|
| Preview flag | `PREVIEW_FEATURES = ON` required. When off, `Msg 195` ("not a recognized built-in function name") | Not required |
| String with an `SQL_*` collation | Accepted | Rejected with `Msg 9847`. Supply a Windows collation |
| `Ankara`/`Ankraa` | 2 edits, `edit_sim` 67 | 1 edit (a transposition counts once), `edit_sim` 83 |
| `Istanbul`/`Ankara`, `jw_sim` | 36 | 53 |

The book's CU7 validation matches the "preview on" column. The CU8 column was taken on CU8 itself, and the RTM behavior (`Msg 195` with preview off) had been measured separately. CU9 and CU10 were not measured. The `COLLATE Latin1_General_100_CI_AS` in the example is there so it runs on both builds. If you create the database with a Windows collation from the start (for example `Latin1_General_100_CI_AS`), you do not need to give the strings a collation.

## 4.5 Long-requested small additions

```17-newfuncs.sql
SELECT 'sql' || '-' || '2025'                    AS pipe_concat,   -- || concatenation
       GREATEST(3,9,4,7)                         AS greatest_v,
       LEAST(3,9,4,7)                            AS least_v,
       CURRENT_DATE                              AS today,
       BASE64_ENCODE(CAST('DMC' AS varbinary(8))) AS b64,
       CAST(BASE64_DECODE('RE1D') AS varchar(8)) AS b64_back;
```

```out
pipe_concat  greatest_v  least_v  today       b64   b64_back
-----------  ----------  -------  ----------  ----  --------
sql-2025     9           3        2026-07-26  RE1D  DMC
```

`PRODUCT()`, a new aggregate computing the product of a set (compound growth, probabilities, etc.):

```18-product.sql
SELECT category, PRODUCT(factor) AS compound
FROM (VALUES ('growth',1.10), ('growth',1.05), ('growth',1.20)) t(category,factor)
GROUP BY category;
```

```out
category  compound
--------  --------
growth    1.386000
```

Also: `UNISTR` (Unicode escapes), `CURRENT_DATE`, `SUBSTRING` with an optional `length` (ANSI alignment), `DATEADD` now accepts `bigint`, and `GENERATE_SERIES` for number sequences:

```sql
SELECT STRING_AGG(CAST(value AS varchar(4)), ',') AS series FROM GENERATE_SERIES(1, 10, 2);
```

```out
series
---------
1,3,5,7,9
```

---

# Part III · Integration, Performance and Security

*Connect the database to services and event streams, scale concurrency, and protect data layer by layer. This is where the real difference shows up in production.*

# 5. Application Integration

SQL Server 2025 makes the database a first-class part of event-driven and service-oriented architectures.

## 5.1 REST calls from T-SQL: `sp_invoke_external_rest_endpoint`

Call a REST/GraphQL endpoint directly from the database: trigger an Azure Function, update a Power BI dashboard, talk to Azure OpenAI, call an on-prem service.

```19-rest.sql
DECLARE @response nvarchar(max);
EXEC sp_invoke_external_rest_endpoint
     @url     = 'https://api.example.com/v1/notify',
     @method  = 'POST',
     @payload = N'{"orderId": 42, "status": "shipped"}',
     @headers = '{"Content-Type":"application/json"}',
     @response = @response OUTPUT;
SELECT JSON_VALUE(@response, '$.result') AS result;
```

> **Security:** The endpoint must be HTTPS + TLS; credentials live in a `DATABASE SCOPED CREDENTIAL`. This feature is enabled via `sp_configure 'external rest endpoint enabled'`.

## 5.2 Automatic REST/GraphQL: Data API Builder (DAB)

**Data API Builder** produces secure REST and GraphQL endpoints from your tables and views **without writing code**. A single JSON configuration is enough, but it has to be complete and three prerequisites must be in place.

1. The `dbo.Articles` table from section 2.2 must exist in `DevBook`.
2. The DAB tool must be installed. I ran this section with **Data API Builder 2.1.7**, and I suggest you pin the version (.NET 10 is required):

```bash
dotnet tool install --global Microsoft.DataApiBuilder --version 2.1.7
```

3. The connection string must be in the `SQL_CONN` environment variable. The configuration file carries the variable name, not the password. Replace `<SA_PASSWORD>` with the password you set in section 1.2, DAB runs on the host, so you must have started the container with `-p 14330:1433` as in section 1.2 (write your own port if you picked a different one):

```bash
export SQL_CONN="Server=localhost,14330;Database=DevBook;User ID=sa;Password=<SA_PASSWORD>;TrustServerCertificate=true;Encrypt=true"
```

Now the full configuration. Save it as `dab-config.json` (the same file is in the repository at `samples/DataApiBuilder/dab-config.json`):

```20-dab-config.json
{
  "$schema": "https://github.com/Azure/data-api-builder/releases/download/v2.1.7/dab.draft.schema.json",
  "data-source": {
    "database-type": "mssql",
    "connection-string": "@env('SQL_CONN')"
  },
  "runtime": {
    "rest": { "enabled": true, "path": "/api" },
    "graphql": { "enabled": true, "path": "/graphql" },
    "host": {
      "mode": "development",
      "authentication": { "provider": "Unauthenticated" }
    }
  },
  "entities": {
    "Article": {
      "source": "dbo.Articles",
      "permissions": [
        { "role": "anonymous", "actions": ["read"] },
        { "role": "authenticated", "actions": ["create", "update"] }
      ]
    }
  }
}
```

The `runtime` section is not optional. With a short configuration that has only `data-source` and `entities`, version 2.1.7 fails at startup with a `NullReferenceException` and the engine never comes up. The `development` mode in the `host` section is for local trials, use `production` in production. The `authenticated` role has write permissions defined, but in this example I only exercised anonymous reads and did not run the write paths.

Run DAB in the folder that holds `dab-config.json`. It looks for that name by default and listens on `http://localhost:5000`:

```bash
dab start
```

REST and GraphQL are now ready, with paging, filtering and row-level security. Ideal for frontend teams. I ran both requests against the `dbo.Articles` data above and both returned HTTP 200. The vectors of the first articles come from the `SIN` and `COS` formula in section 2.2.

**REST:** `GET /api/Article?$first=2`

```bash
curl -s 'http://localhost:5000/api/Article?$first=2'
```

```out real DAB response: with no code written (vector column included)
{"value":[{"id":1,"title":"Article 1","embedding":[6.4420003e-001,7.6480001e-001,9.6359998e-001,-3.2330000e-001,-1.5770000e-001]},{"id":2,"title":"Article 2","embedding":[9.8540002e-001,1.7000000e-001,5.1550001e-001,-7.9100001e-001,-6.3129997e-001]}],"nextLink":"http://localhost:5000/api/Article?$first=2&$after=W3siRW50aXR5TmFtZSI6IkFydGljbGUiLCJGaWVsZE5hbWUiOiJpZCIsIkZpZWxkVmFsdWUiOjIsIkRpcmVjdGlvbiI6MH1d"}
```

The `nextLink` in the response is used to fetch the next page. In DAB's REST output the vector components come in scientific notation such as `6.4420003e-001`. The value is the same as `0.6442`, the difference comes from float32 rounding.

**GraphQL:** the `articles(first: 2)` query. The query name is the plural of the `Article` entity.

```bash
curl -s -H "Content-Type: application/json" \
  -d '{"query":"{ articles(first: 2) { items { id title embedding } } }"}' \
  http://localhost:5000/graphql
```

```out real DAB response (GraphQL)
{"data":{"articles":{"items":[{"id":1,"title":"Article 1","embedding":[0.6442,0.7648,0.9636,-0.3233,-0.1577]},{"id":2,"title":"Article 2","embedding":[0.9854,0.17,0.5155,-0.791,-0.6313]}]}}}
```

## 5.3 For AI agents: SQL MCP Server

The **SQL MCP Server** (via Data API Builder) lets custom or Foundry AI agents connect to the database in a **secure, governed** way. Tools like GitHub Copilot and Cursor can reason over the schema and data through MCP. Azure SQL Hyperscale also exposes a direct SQL MCP endpoint.

## 5.4 Event streaming: Change Event Streaming (CES)

CES publishes DML changes (insert/update/delete), **with schema plus old/new values**, near real time to **Azure Event Hubs**. Format: **CloudEvent** (JSON or Avro Binary). It is the event-driven successor to CDC, for keeping microservices, cache invalidation and search indexing in sync with data.

![Figure 6: Change streaming, DML → CES → Event Hubs (CloudEvent) → consumers](../assets/en/fig-ces.png)

**Field example: keep search and cache in sync with data.** When an order is updated, CES publishes the change to Event Hubs as a CloudEvent; a consumer microservice picks up the event and refreshes the search index and cache. That solves the "the database was written but the search results/cache are stale" problem without a polling job or extra code on the application side.

> CES is a **preview** feature (`PREVIEW_FEATURES`). Upgrade note: the old **Synapse Link** was removed; the new path for analytical replication is **Fabric Mirroring** (see Chapter 8).

---

# 6. Concurrency and Performance

The engine improvements that most affect a developer's daily life.

## 6.1 Optimized Locking

**Optimized Locking** radically reduces lock memory and blocking. Two mechanisms: **Lock After Qualification (LAQ)** (a row is locked only after it qualifies) and **Transaction-ID (TID) locking**. The result: lock escalation is largely eliminated, with far less blocking under high-concurrency OLTP.

![Figure 7: Traditional locking locks the whole page/table; Optimized Locking locks only the qualifying row](../assets/en/fig-locking.png)

In SQL Server 2025 Optimized Locking is **off by default** and is enabled per database (it is always on in Azure SQL Database). The prerequisite is **Accelerated Database Recovery (ADR)**. **RCSI** is needed as well because the LAQ component is in effect only when RCSI is on. On a new database `IsOptimizedLockingOn` stays `0` even after ADR and RCSI are enabled, so you have to turn the feature on separately with `OPTIMIZED_LOCKING = ON`:

```21-optimized-locking.sql
ALTER DATABASE DevBook SET ACCELERATED_DATABASE_RECOVERY = ON;
ALTER DATABASE DevBook SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;
ALTER DATABASE DevBook SET OPTIMIZED_LOCKING = ON;

SELECT is_accelerated_database_recovery_on AS adr,
       is_read_committed_snapshot_on       AS rcsi,
       is_optimized_locking_on             AS optimized_locking
FROM sys.databases WHERE name = 'DevBook';
```

```out
adr  rcsi  optimized_locking
---  -----  -----------------
1    1      1
```

You can read the real state of the setting at any time with `SELECT DATABASEPROPERTYEX(DB_NAME(), 'IsOptimizedLockingOn');` (`1` on, `0` off, `NULL` feature not available).

**Field example: an order counter during a flash sale.** When a discount starts, thousands of concurrent orders update a shared stock/counter row. Classic locking escalates to page/table locks and blocking explodes. With ADR + optimized locking, only the qualifying row is locked, so throughput rises noticeably; moving the hottest counters to In-Memory OLTP (Chapter 6.5) speeds it up further.

## 6.2 Optional Parameter Plan Optimization (OPPO)

A new cure for the classic "catch-all" query problem (optional/NULL parameters stuck on a single plan). OPPO extends the Parameter Sensitive Plan Optimization (PSPO) infrastructure to produce **different plans for optional parameter values**, reducing the performance collapse of the `WHERE (@x IS NULL OR col = @x)` pattern.

## 6.3 The Intelligent Query Processing (IQP) family

Features that speed up existing workloads with minimal effort. The 2025 additions:

| Feature | What it does |
|---|---|
| CE feedback for expressions | Cardinality estimation learns from history at the expression level |
| OPPO | Multiple plans by optional parameter |
| DOP feedback (on by default) | Tunes degree of parallelism from history |
| Query Store for secondaries (on by default) | Query Store also on readable secondaries |
| ABORT_QUERY_EXECUTION hint | Blocks future execution of a known problematic query |

## 6.4 Catch regressions with Query Store

Query Store keeps plan history and runtime statistics; you can find a regressed query and force the good plan. The `query_id` and `plan_id` values differ in every database, so we do not hard-code a pair below. First we run a small stored procedure so that Query Store has something to record:

```22-query-store.sql
ALTER DATABASE DevBook SET QUERY_STORE = ON (OPERATION_MODE = READ_WRITE, QUERY_CAPTURE_MODE = ALL);
GO
CREATE OR ALTER PROCEDURE dbo.usp_QsDemo AS
    SELECT COUNT(*) AS n FROM dbo.Articles WHERE id > 10;
GO
EXEC dbo.usp_QsDemo;
GO 3
EXEC sys.sp_query_store_flush_db;   -- write the in-memory records to disk
GO
```

The list you look at when hunting regressions sorts the average duration per plan from largest to smallest. A query and its plan are matched through `p.query_id = q.query_id`:

```22-query-store-find.sql
SELECT TOP 10 q.query_id, p.plan_id, rs.avg_duration, rs.count_executions
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_plan  p ON p.plan_id  = rs.plan_id
JOIN sys.query_store_query q ON q.query_id = p.query_id
ORDER BY rs.avg_duration DESC;
```

To force a plan we read the real pair from Query Store, force it, confirm it with `is_forced_plan`, and remove the forcing because the test is over:

```22-query-store-force.sql
DECLARE @query_id bigint, @plan_id bigint;
SELECT TOP (1) @query_id = q.query_id, @plan_id = p.plan_id
FROM sys.query_store_query q
JOIN sys.query_store_plan p ON p.query_id = q.query_id
WHERE q.object_id = OBJECT_ID('dbo.usp_QsDemo')
ORDER BY p.last_execution_time DESC;

EXEC sys.sp_query_store_force_plan   @query_id = @query_id, @plan_id = @plan_id;
SELECT query_id, plan_id, is_forced_plan FROM sys.query_store_plan WHERE plan_id = @plan_id;

-- test is over, remove the forcing
EXEC sys.sp_query_store_unforce_plan @query_id = @query_id, @plan_id = @plan_id;
SELECT query_id, plan_id, is_forced_plan FROM sys.query_store_plan WHERE plan_id = @plan_id;
```

```out
query_id  plan_id  is_forced_plan
--------  -------  --------------
144       7        1

query_id  plan_id  is_forced_plan
--------  -------  --------------
144       7        0
```

The identifier values (`144`, `7`) belong to this test and will differ on your system. The earlier example hard-coded `@query_id = 42, @plan_id = 7`, a pair that points at a query Query Store does not hold, and raised `Msg 12402` on a clean database.

## 6.5 In-Memory OLTP: memory-optimized tables for the hot path

For "hot" tables that need very high write throughput (counters, sessions, queues), **memory-optimized tables** run lock- and latch-free. First you need a `MEMORY_OPTIMIZED_DATA` filegroup. The file path depends on the platform. In a Linux container the data directory is under `/var/opt/mssql/data/`, on Windows it is SQL Server's own data directory (on a default instance a path such as `C:\Program Files\Microsoft SQL Server\MSSQL17.MSSQLSERVER\MSSQL\DATA\`). Instead of typing the path by hand, the example reads the server's default data path with `SERVERPROPERTY('InstanceDefaultDataPath')`, so the same script runs on both platforms:

```27-inmemory.sql
ALTER DATABASE DevBook ADD FILEGROUP imoltp CONTAINS MEMORY_OPTIMIZED_DATA;

-- The file path depends on the platform: read the server's default data path
DECLARE @sql nvarchar(max) = N'ALTER DATABASE DevBook ADD FILE (name=''imoltp1'', filename='''
    + CAST(SERVERPROPERTY('InstanceDefaultDataPath') AS nvarchar(260)) + N'imoltp1'') TO FILEGROUP imoltp;';
EXEC sys.sp_executesql @sql;
GO
CREATE TABLE dbo.HotCounter (Id int PRIMARY KEY NONCLUSTERED, Hits bigint)
    WITH (MEMORY_OPTIMIZED = ON, DURABILITY = SCHEMA_AND_DATA);
INSERT dbo.HotCounter VALUES (1, 0);
UPDATE dbo.HotCounter SET Hits = Hits + 1 WHERE Id = 1;
SELECT name, is_memory_optimized, durability_desc FROM sys.tables WHERE name='HotCounter';
```

```out
name        is_memory_optimized  durability_desc
----------  -------------------  ---------------
HotCounter  1                    SCHEMA_AND_DATA
```

`DURABILITY = SCHEMA_AND_DATA` keeps the data durable; `SCHEMA_ONLY` keeps only the schema (data is lost on restart, ideal, and fastest, for transient/session data).

---

# 7. Security (A Developer's Responsibility)

Security is not only the DBA's job but also the coder's. What a developer needs to know in SQL Server 2025.

## 7.1 Always parameterize: SQL Injection

Even the new RegEx/JSON functions do not excuse building queries by string concatenation. Always use parameterized commands (`SqlParameter`, EF Core, Dapper parameterize automatically). If dynamic SQL is unavoidable, use `sp_executesql` + parameters.

## 7.2 Protect data layer by layer

| Layer | Tool | When |
|---|---|---|
| Encryption in use | Always Encrypted (+ secure enclaves) | Even the DBA must not see it; equality-plus queries with enclaves |
| Row isolation | Row-Level Security (RLS) | Tenant separation in multi-tenant apps |
| Masking | Dynamic Data Masking (DDM) | Hide PII in the UI |
| Tamper evidence | Ledger | Cryptographic verifiability / compliance |
| Bulk encryption | TDE + AKV/Managed HSM | Encrypted data at rest |

![Figure 8: Defense in depth: each layer from transport to disk adds a distinct safeguard](../assets/en/fig-security.png)

## 7.3 RLS + DDM: a live example and an important caveat

We try two separate mechanisms on the same table and show what each one does on its own. **RLS** (row-level security) decides which **rows** a session sees. **DDM** (dynamic data masking) decides how the **value of a column** in a visible row is presented. The `Tckn` column is the Turkish national ID number.

Setup first: the table, two low-privilege users without a login (`Tenant10`, `Tenant20`) and the tenant filter:

```23-rls-ddm.sql
CREATE TABLE dbo.Customers (
    Id       int,
    TenantId int,
    Tckn     char(11) MASKED WITH (FUNCTION = 'partial(0,"*********",2)')
);
INSERT dbo.Customers VALUES (1,10,'12345678901'), (2,20,'98765432109');

CREATE USER Tenant10 WITHOUT LOGIN;
CREATE USER Tenant20 WITHOUT LOGIN;
GRANT SELECT ON dbo.Customers TO Tenant10, Tenant20;
GO
CREATE FUNCTION dbo.fn_TenantFilter(@TenantId int) RETURNS TABLE WITH SCHEMABINDING AS
RETURN SELECT 1 AS allowed
       WHERE @TenantId = CAST(SESSION_CONTEXT(N'TenantId') AS int)
          OR IS_MEMBER('db_owner') = 1;
GO
CREATE SECURITY POLICY dbo.TenantPolicy
    ADD FILTER PREDICATE dbo.fn_TenantFilter(TenantId) ON dbo.Customers
    WITH (STATE = ON);
```

The filter hides a row unless the session's `TenantId` context value matches the row's `TenantId`. Members of `db_owner` see everything. We run four checks as different sessions with different permissions:

```23-rls-ddm-check.sql
-- 1) dbo: db_owner ve UNMASK yetkili
SELECT 'dbo' AS who, Id, TenantId, Tckn FROM dbo.Customers ORDER BY Id;

-- 2) Tenant10: dusuk yetkili, UNMASK yok
EXECUTE AS USER = 'Tenant10';
EXEC sp_set_session_context N'TenantId', 10;
SELECT 'Tenant10' AS who, Id, TenantId, Tckn FROM dbo.Customers ORDER BY Id;
REVERT;

-- 3) Tenant20: dusuk yetkili, UNMASK yok
EXECUTE AS USER = 'Tenant20';
EXEC sp_set_session_context N'TenantId', 20;
SELECT 'Tenant20' AS who, Id, TenantId, Tckn FROM dbo.Customers ORDER BY Id;
REVERT;

-- 4) Tenant10'a UNMASK ver: satir kumesi ayni kalir, yalniz Tckn degeri acilir
GRANT UNMASK TO Tenant10;
EXECUTE AS USER = 'Tenant10';
EXEC sp_set_session_context N'TenantId', 10;
SELECT 'Tenant10+UNMASK' AS who, Id, TenantId, Tckn FROM dbo.Customers ORDER BY Id;
REVERT;
REVOKE UNMASK FROM Tenant10;
```

```out
who              Id  TenantId  Tckn
---------------  --  --------  -----------
dbo              1   10        12345678901
dbo              2   20        98765432109

who              Id  TenantId  Tckn
---------------  --  --------  -----------
Tenant10         1   10        *********01

who              Id  TenantId  Tckn
---------------  --  --------  -----------
Tenant20         2   20        *********09

who              Id  TenantId  Tckn
---------------  --  --------  -----------
Tenant10+UNMASK  1   10        12345678901
```

The output separates the two effects. The row count depends only on RLS: `Tenant10` and `Tenant20` each see their own single row, `dbo` sees two rows. Whether `Tckn` is clear or masked depends only on DDM and the `UNMASK` permission: when `UNMASK` is granted the row set stays the same and only the value is revealed. The catalog confirms that both mechanisms are defined:

```sql
SELECT (SELECT COUNT(*) FROM sys.security_predicates WHERE target_object_id = OBJECT_ID('dbo.Customers')) AS rls_predicates,
       (SELECT COUNT(*) FROM sys.masked_columns WHERE object_id = OBJECT_ID('dbo.Customers')) AS masked_columns;
```

```out
rls_predicates  masked_columns
--------------  --------------
1               1
```

> **Note:** In this test the session itself sets the `TenantId` context value with `sp_set_session_context`. Because a user could change that value, a real application should have the layer that opens the connection lock the value with `@read_only = 1` and should not give users direct access to the database.

> **Masking ≠ authorization.** Above, the `dbo` session (which holds `UNMASK`) sees the real Tckn, and so does `Tenant10` once `UNMASK` is granted; masking only hides the **presentation** and is exposed to inference via `WHERE`/`ORDER BY`. For a real privacy boundary you need **RLS + Always Encrypted**. Treat DDM as a "shoulder-surfing reducer", not "security".

## 7.4 2025 security updates

- **PBKDF2 password hashing by default** → NIST SP 800-63b compliance.
- **TLS 1.3 + TDS 8.0**: enforce with `Encrypt=Strict` in the connection string.
- **Managed Identity** (Azure Arc) for keyless identity on outbound connections; **EKM** now supports **Managed HSM**.
- **Purview access policies removed** → replaced by fixed server roles (`##MS_DatabaseConnector##`, etc.).

## 7.5 Ledger: an unalterable, undeletable audit trail

When you must **cryptographically prove** that audit/compliance records haven't been tampered with, Ledger is exactly the tool. An **append-only ledger** table accepts only `INSERT`; `UPDATE`/`DELETE` are rejected by the engine:

```28-ledger.sql
CREATE TABLE dbo.AuditLog (Id int IDENTITY PRIMARY KEY, Actor sysname, Action nvarchar(50))
    WITH (LEDGER = ON (APPEND_ONLY = ON));
INSERT dbo.AuditLog (Actor, Action) VALUES ('ada','GRANT'), ('linus','REVOKE');
UPDATE dbo.AuditLog SET Action = 'x' WHERE Id = 1;   -- rejected
```

```out real result of the UPDATE attempt
Msg 37359, Level 16: Updates are not allowed for the append only Ledger table 'dbo.AuditLog'.
```

Updatable ledger tables also exist, they keep history via system-versioning and an automatic ledger view; each row's cryptographic hash can be verified through `sys.database_ledger_transactions`. Append-only is the simplest option for **insert-only** audit streams that need protection against deletion/tampering.

> Keeping the ledger in the **database** rather than the application also prevents the audit trail from being corrupted by an application bug or malicious access.

**Field example: a compliance audit trail (GDPR/KVKK).** You must prove that the "who accessed which data, when" record has not been altered afterwards. An append-only ledger table holds this trail; an auditor can verify the records' cryptographic integrity through `sys.database_ledger_transactions`. The record is secured in the engine, not in the application layer.

## 7.6 Always Encrypted: not even the DBA can read it (live, local)

With Always Encrypted, data is encrypted **on the client**; the server, including the DBA, only ever sees ciphertext, and the key never lives on the server. I set this up **fully locally** (with no Azure or Windows certificate store): a self-signed RSA certificate as the Column Master Key, and a **custom key store provider** (`SqlColumnEncryptionKeyStoreProvider`) in `Microsoft.Data.SqlClient`. The full, compiling code: `samples/AlwaysEncryptedDemo`. The sample can be run again safely: a normal run does not delete the existing table, rows or keys. To start over you have to run `dotnet run -- --reset`.

```31-always-encrypted.sql
CREATE COLUMN MASTER KEY CMK1 WITH (KEY_STORE_PROVIDER_NAME='DMC_LOCAL', KEY_PATH='local/dmc-cmk');
CREATE COLUMN ENCRYPTION KEY CEK1 WITH VALUES
  (COLUMN_MASTER_KEY=CMK1, ALGORITHM='RSA_OAEP', ENCRYPTED_VALUE=0x...);   -- produced by the client

CREATE TABLE dbo.Patients (
  Id int IDENTITY PRIMARY KEY, Name nvarchar(60),
  Ssn nvarchar(16) COLLATE Latin1_General_BIN2
      ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY=CEK1, ENCRYPTION_TYPE=DETERMINISTIC,
                      ALGORITHM='AEAD_AES_256_CBC_HMAC_SHA_256'));
```

A **client** that adds `Column Encryption Setting=Enabled` to the connection string and registers the provider sees the plaintext (I ran this myself):

```out client (AE enabled): decrypted
Id  Name          Ssn
--  ------------  -----------
1   Ada Lovelace  12345678901
2   Linus T.      98765432109
```

The same rows, in a **plain query** with no key (typical DBA access), are only ciphertext:

```out plain sqlcmd (no key): ciphertext
Id  Name          Ssn
--  ------------  ------------------------------------------
1   Ada Lovelace  0x01BB7ED4FA4BEF8EC7F92F62643801121A131A...
2   Linus T.      0x013C9A5AF77F693B2C08E79892914AAC4E68021...
```

The catalog confirms it too: the `Ssn` column is DETERMINISTIC-encrypted with `CEK1`/`CMK1`, provider `DMC_LOCAL`. Deterministic encryption allows equality search and joins (a `BIN2` collation is required on text columns); for maximum privacy use RANDOMIZED. **The difference from DDM (Chapter 7.3):** masking only hides the presentation; with Always Encrypted the key lives on the client, so the server can never see the data under any circumstances.

---

# Part IV · Code, Production and Practice

*Connect from code, upgrade safely, fix errors quickly, and finish with real-world recipes.*

# 8. Connecting from Code

## 8.1 .NET (Microsoft.Data.SqlClient)

Native vectors require **6.1.0+**. Connection string with strict encryption (TDS 8.0):

```24-connection.cs
var cs = "Server=tcp:localhost,1433;Database=DevBook;User Id=app;Password=***;"
       + "Encrypt=Strict;TrustServerCertificate=False;";
await using var conn = new SqlConnection(cs);
await conn.OpenAsync();

// Vector parameter (Microsoft.Data.SqlClient 6.1+ / .NET 10 SqlDbType.Vector)
var cmd = new SqlCommand(
    "SELECT TOP 5 id, title FROM dbo.Articles ORDER BY VECTOR_DISTANCE('cosine', embedding, @q)", conn);
cmd.Parameters.Add(new SqlParameter("@q", new SqlVector<float>(queryEmbedding)));
await using var r = await cmd.ExecuteReaderAsync();
```

## 8.2 EF Core 10: semantic search

```25-efcore-search.cs
var q = new SqlVector<float>(queryEmbedding);
var results = await db.Articles
    .Select(a => new {
        a.Title,
        Distance = EF.Functions.VectorDistance("cosine", a.Embedding, q) })
    .OrderBy(x => x.Distance)
    .Take(10)
    .ToListAsync();
```

## 8.3 Python (pyodbc)

```26-python.py
import pyodbc, json
cn = pyodbc.connect(
    "DRIVER={ODBC Driver 18 for SQL Server};SERVER=localhost;DATABASE=DevBook;"
    "UID=app;PWD=***;Encrypt=yes;TrustServerCertificate=yes")
cur = cn.cursor()
qv = json.dumps([0.3, 0.3, 0.3, 0.3, 0.3])   # send the vector as a JSON array
cur.execute("""
    SELECT TOP (3) id, title, VECTOR_DISTANCE('cosine', embedding, CAST(? AS vector(5))) AS dist
    FROM dbo.Articles ORDER BY dist""", qv)
for row in cur.fetchall():
    print(row.id, row.title, row.dist)
```

> **Tip:** On drivers that don't yet know native vectors (ODBC/JDBC), send the vector as **JSON array text** and convert with `CAST(... AS vector(n))`, SQL Server also accepts vectors as text for backward compatibility.

---

# 9. Upgrade and Compatibility (Developer Checklist)

- **Compatibility level 170**: Some new functions (`AI_GENERATE_CHUNKS`, etc.) require it.
- **Discontinued components:** Data Quality Services, Master Data Services, **Synapse Link** (→ **Fabric Mirroring**), Purview access policies, **Web edition**. If your code/workflow depends on these, plan a migration.
- **Deprecated:** hot add CPU, lightweight pooling / fiber mode.
- **Driver versions:** For native vectors, `Microsoft.Data.SqlClient` 6.1+, EF Core 10, .NET 10 (`SqlDbType.Vector`).
- **Preview → GA:** Vector index / `VECTOR_SEARCH`, CES, fuzzy matching are preview on the box product (fuzzy matching is generally available from CU11 and needs no flag). Tie production decisions to the GA timeline and to the CU you run, and remember `PREVIEW_FEATURES` is required for preview features.
- **Box vs cloud:** The DiskANN "latest version" index + `WITH APPROXIMATE` is currently only on Azure SQL DB / Fabric SQL; on the box use `VECTOR_SEARCH ... TOP_N`.
- **Free development SKUs:** Standard Developer and Enterprise Developer, fully featured, non-production licenses.

---

# 10. Common Errors and Troubleshooting

This table collects the errors I actually hit while testing and their fixes, the points that cost the most time when working with the vector/AI features.

| Error (message) | Cause | Fix |
|---|---|---|
| `Msg 1934 … CREATE VECTOR INDEX failed … 'QUOTED_IDENTIFIER'` | `QUOTED_IDENTIFIER` is off in the session (sqlcmd default) | `SET QUOTED_IDENTIFIER ON;` before the index |
| `Msg 102 … Incorrect syntax near 'APPROXIMATE'` | `WITH APPROXIMATE` doesn't exist on the box product | Use `VECTOR_SEARCH … TOP_N` on the box; `WITH APPROXIMATE` is Azure SQL DB/Fabric only |
| `Msg 102 … Incorrect syntax near '='` | `REGEXP_LIKE(...) = 0`, a predicate used as a scalar | `WHERE NOT REGEXP_LIKE(...)` or `CASE WHEN REGEXP_LIKE(...)` |
| `Msg 207 … Invalid column name 'id'` (VECTOR_SEARCH) | Table column referenced via the result alias | Table columns via the **table alias**, `distance` via the **result alias** |
| `Msg 42227 … Cannot find a vector index with metric 'cosine'` | No index, or its metric doesn't match | `CREATE VECTOR INDEX … WITH (METRIC='cosine', …)` with the same metric |
| `Msg 195 … 'REGEXP_LIKE' is not a recognized built-in function name` | Compatibility level is below 170. `REGEXP_LIKE`, `REGEXP_MATCHES` and `REGEXP_SPLIT_TO_TABLE` need level 170 and do not need `PREVIEW_FEATURES` (`REGEXP_REPLACE`, `REGEXP_SUBSTR`, `REGEXP_INSTR` and `REGEXP_COUNT` also work at 160) | `ALTER DATABASE … SET COMPATIBILITY_LEVEL = 170;` |
| `Msg 195 … 'EDIT_DISTANCE' is not a recognized built-in function name` | The fuzzy matching functions are not available on the box product while `PREVIEW_FEATURES` is off (measured on CU8, depends on the build, see section 4.4) | `ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON;` |
| `AI_GENERATE_CHUNKS` not found | Compatibility level < 170 | `ALTER DATABASE … SET COMPATIBILITY_LEVEL = 170;` |
| Vector index/search behaves as if absent | `PREVIEW_FEATURES` is off | `ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON;` |

> **Golden rule:** In a database that uses vector/AI, guarantee the trio at the start of the session, `PREVIEW_FEATURES = ON`, `COMPATIBILITY_LEVEL = 170`, `SET QUOTED_IDENTIFIER ON`.

---

# 11. Practical Recipes (Cookbook)

I ran and verified every recipe below myself.

## 11.1 Hybrid search: vector + keyword

Combine semantic proximity with a classic filter, `WHERE` filters first, then vector distance ranks:

```r11-hybrid.sql
DECLARE @qv vector(5) = '[0.3,0.3,0.3,0.3,0.3]';
SELECT TOP (3) id, title, VECTOR_DISTANCE('cosine', embedding, @qv) AS dist
FROM dbo.Articles
WHERE title LIKE '%1%'          -- keyword / category filter
ORDER BY dist;                  -- semantic ranking
```

## 11.2 A JSON audit log

Store changes as schemaless `json`, analyze with a query:

```r11-audit.sql
CREATE TABLE dbo.Audit (Id int IDENTITY, Event json);
INSERT dbo.Audit (Event) VALUES
 (N'{"user":"ada","action":"login","ok":true}'),
 (N'{"user":"ada","action":"delete","ok":false}');

SELECT JSON_VALUE(Event,'$.user') AS usr, COUNT(*) AS delete_count
FROM dbo.Audit
WHERE JSON_VALUE(Event,'$.action') = 'delete'
GROUP BY JSON_VALUE(Event,'$.user');
```

```out
usr  delete_count
---  ------------
ada  1
```

## 11.3 Push validation into the table: a RegEx `CHECK` constraint

Reject invalid data at the engine level, without trusting the application:

```r11-check.sql
CREATE TABLE dbo.Signup (
    email nvarchar(200) CHECK (REGEXP_LIKE(email, '^[\w.+-]+@[\w-]+\.[\w.-]+$'))
);
INSERT dbo.Signup VALUES ('ok@dmc.com');   -- accepted
INSERT dbo.Signup VALUES ('bad@@');        -- CHECK violation → rejected
```

> Because `REGEXP_LIKE` is a predicate, it can be used directly in a `CHECK` constraint, even if the application layer is bypassed, an invalid email cannot enter the table.

## 11.4 End-to-end mini-project: real semantic search

I ran these examples on SQL Server 2025 myself: I turned real documents into vectors with a local embedding model (Ollama `all-minilm`, 384 dims), loaded them into a `vector(384)` column, and searched with live `VECTOR_DISTANCE`. (In production you generate embeddings with `AI_GENERATE_EMBEDDINGS` + Azure OpenAI, see Chapter 2.4; don't forget the engine's HTTPS requirement.)

**1) Load the knowledge base with ready-made vectors.** The `examples/01-semantic-search-kb.sql` script in the repository creates the `dbo.Kb` table with 6 documents and a `dbo.KbQuery` table that holds a fixed question vector. The vectors are real 384-dimension embeddings taken from the Ollama `all-minilm` model. Running the script needs no model or external service, and on an empty lab it creates `DevBook` if it does not exist. Run it from the repository root (container name and password as in section 1.2):

```bash
docker cp examples/01-semantic-search-kb.sql sqldev2025:/tmp/kb.sql
docker exec sqldev2025 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$SA_PASSWORD" -C -No -b -i /tmp/kb.sql
```

Check the load, every document must be 384-dimensional:

```project-1.sql
SELECT id, VECTORPROPERTY(embedding, 'Dimensions') AS dims, LEFT(chunk, 50) AS chunk
FROM dbo.Kb ORDER BY id;
```

```out
id  dims  chunk
--  ----  --------------------------------------------------
1   384   SQL Server 2025 offers a built-in vector type and
2   384   Optimized Locking reduces lock blocking and memory
3   384   The native JSON type stores documents in a binary
4   384   Regular expression functions provide pattern match
5   384   Change Event Streaming publishes changes to Azure
6   384   Always Encrypted keeps data hidden even from the d
```

**2) Fetch the 3 nearest documents with the fixed question vector** (live output):

```project-2.sql
DECLARE @q vector(384) = (SELECT embedding FROM dbo.KbQuery WHERE id = 1);
SELECT TOP (3) id, chunk, ROUND(VECTOR_DISTANCE('cosine', embedding, @q), 4) AS dist
FROM dbo.Kb ORDER BY dist, id;
```

Question: *"how do I find semantically similar text in the database?"*

```out
id  chunk                                                                                             dist
--  ------------------------------------------------------------------------------------------------  ------
1   SQL Server 2025 offers a built-in vector type and DiskANN index for semantic similarity search.   0.4082
3   The native JSON type stores documents in a binary format and speeds up indexed queries.           0.7696
4   Regular expression functions provide pattern matching and validation without CLR.                 0.8225
```

The expected neighbor ids are `1, 3, 4`. Semantic search works: although the question shares no keyword with it, the nearest document (0.41) is #1, which talks about **semantic search**, and JSON (0.77) and RegEx (0.82) are clearly farther. The distance gap shows the ranking is genuinely meaning-based. We wrote `ORDER BY dist, id` so the order stays fixed when distances are equal.

**If you want to produce your own embeddings.** `samples/SemanticSearch/make-kb.py` produces the same data from a local Ollama model. Download the model with `ollama pull all-minilm` and run `python3 samples/SemanticSearch/make-kb.py kb.sql query.txt`. The ready-made data in the repository was produced with this script, and running the script produced `INSERT` lines identical to the ones in the repository. If you change the model or the document list the vector size may change, in which case update the `vector(384)` definition in the table.

**3) Serve it as an API, without writing a single line of code.** Expose the same table over REST with Data API Builder (see section 5.2 for installation and prerequisites). A ready-made configuration for this mini project is in `samples/DataApiBuilder/dab-config-kb.json`. The entities part of that configuration:

```project-3.json
{
  "entities": {
    "Kb": {
      "source": "dbo.Kb",
      "rest": { "path": "/Kb" },
      "permissions": [
        { "role": "anonymous", "actions": ["read"] }
      ]
    },
    "KbSearch": {
      "source": {
        "object": "dbo.usp_KbSearch",
        "type": "stored-procedure",
        "parameters": { "question_id": 1, "top": 3 }
      },
      "rest": { "path": "/KbSearch", "methods": ["GET"] },
      "graphql": { "enabled": false },
      "permissions": [
        { "role": "anonymous", "actions": ["execute"] }
      ]
    }
  }
}
```

It serves two different things, do not mix them up. The `Kb` entity is a plain read of the table and does no semantic ranking:

```bash
curl -s 'http://localhost:5000/api/Kb?$first=3&$select=id,chunk'
```

```out real DAB response: table read (first three rows by id, not semantic ranking)
{"value":[{"id":1,"chunk":"SQL Server 2025 offers a built-in vector type and DiskANN index for semantic similarity search."},{"id":2,"chunk":"Optimized Locking reduces lock blocking and memory under high-concurrency OLTP workloads."},{"id":3,"chunk":"The native JSON type stores documents in a binary format and speeds up indexed queries."}],"nextLink":"http://localhost:5000/api/Kb?$first=3&$select=id,chunk&$after=W3siRW50aXR5TmFtZSI6IktiIiwiRmllbGROYW1lIjoiaWQiLCJGaWVsZFZhbHVlIjozLCJEaXJlY3Rpb24iOjB9XQ=="}
```

Semantic ranking is served by the `dbo.usp_KbSearch` stored procedure. The script creates it and it runs the same query as above:

```bash
curl -s 'http://localhost:5000/api/KbSearch?question_id=1'
```

```out real DAB response: semantic search (same ids as SQL: 1, 3, 4)
{"value":[{"id":1,"chunk":"SQL Server 2025 offers a built-in vector type and DiskANN index for semantic similarity search.","dist":0.4082},{"id":3,"chunk":"The native JSON type stores documents in a binary format and speeds up indexed queries.","dist":0.7696},{"id":4,"chunk":"Regular expression functions provide pattern matching and validation without CLR.","dist":0.8225}]}
```

The result: **chunk (live) → embed (real model) → store (`vector`) → search (`VECTOR_DISTANCE`, live) → serve (DAB REST, live)**, all database-centric, with no separate vector DB or search service.

---

# 12. SQL Server 2022 → 2025: Developer Differences

| Topic | SQL Server 2022 | SQL Server 2025 |
|---|---|---|
| Vector search | None (external vector DB) | Built-in `vector` type + `VECTOR_SEARCH` + DiskANN |
| Embedding generation | In the application layer | In T-SQL: `AI_GENERATE_EMBEDDINGS` / `EXTERNAL MODEL` |
| JSON | `nvarchar(max)` + functions | Real `json` type (binary, indexable) |
| Pattern matching | `LIKE` / CLR | Built-in `REGEXP_*` functions |
| Concurrency | Classic locking | Optimized Locking (LAQ + TID) |
| API generation | Manual / external | Data API Builder (automatic REST/GraphQL) |
| Change streaming | CDC / CT | Change Event Streaming → Event Hubs |
| AI agent access | None | SQL MCP Server |
| .NET vectors | None | `Microsoft.Data.SqlClient` 6.1 `SqlVector<float>`, EF Core 10 |
| Compatibility level | 160 | 170 |

---

# Appendices

*Quick reference: glossary, primary sources and the author.*

# 13. Glossary

- **Embedding**: A fixed-length array of numbers (a vector) that represents the meaning of text/media.
- **Vector (`vector(n)`)**: An n-dimensional float32 array; the basis of similarity search.
- **kNN (exact)**: An **exact** search that compares against all rows to find the nearest k neighbors.
- **ANN (approximate)**: An **approximate**, much faster nearest-neighbor search over an index (DiskANN).
- **DiskANN**: A disk/scale-friendly graph-based approximate nearest neighbor index algorithm.
- **RAG**: Retrieval-Augmented Generation; fetching relevant chunks and giving them to an LLM as context.
- **Cosine / Euclidean / Dot**: the distance metrics supported by `VECTOR_DISTANCE`.
- **LAQ**: Lock After Qualification; the Optimized Locking mechanism that locks a row only after it qualifies.
- **ADR / RCSI**: Accelerated Database Recovery / Read Committed Snapshot Isolation; prerequisites of Optimized Locking.
- **MCP**: Model Context Protocol; a standard way for AI agents to access tools/data sources.
- **CES**: Change Event Streaming; publishing DML changes to Event Hubs as CloudEvents.
- **DAB**: Data API Builder; a tool that generates automatic REST/GraphQL from tables/views.
- **TDS 8.0**: Tabular Data Stream 8; the SQL Server wire protocol encrypted with TLS 1.3.
- **PREVIEW_FEATURES**: the database-scoped configuration that enables preview features.

---

# 14. References

All feature and function names and their GA / preview status are verified against the primary Microsoft sources below. I executed the examples on SQL Server 2025 (RTM-CU7, 17.0.4065.4). The fuzzy matching example was also run on CU8 (17.0.4075.5) and CU11 (17.0.5065.9), and the results are listed separately in section 4.4.

- Microsoft Learn, What's New in SQL Server 2025 (17.x): https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2025
- CREATE EXTERNAL MODEL (T-SQL): https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-model-transact-sql
- AI_GENERATE_EMBEDDINGS (T-SQL): https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-embeddings-transact-sql
- AI_GENERATE_CHUNKS (T-SQL): https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-chunks-transact-sql
- VECTOR_SEARCH (T-SQL): https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql
- vector data type (T-SQL): https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type
- Vector support in SqlClient (ADO.NET): https://learn.microsoft.com/en-us/sql/connect/ado-net/sql/vector-data-sql-server
- EF Core, SQL Server Vector Search: https://learn.microsoft.com/en-us/ef/core/providers/sql-server/vector-search
- SqlVector with EF Core and Dapper (Azure SQL Dev Corner): https://devblogs.microsoft.com/azure-sql/using-the-new-sqlvector-type-with-ef-core-and-dapper/
- SQL Server 2025 vectors/AI (Azure SQL Dev Corner): https://devblogs.microsoft.com/azure-sql/sql-server-2025-embraces-vectors-setting-the-foundation-for-empowering-your-data-with-ai/
- JSON data type (T-SQL): https://learn.microsoft.com/en-us/sql/t-sql/data-types/json-data-type
- Optimized locking: https://learn.microsoft.com/en-us/sql/relational-databases/performance/optimized-locking
- Data API Builder: https://learn.microsoft.com/en-us/azure/data-api-builder/overview
- Change event streaming: https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/change-event-streaming/overview
- SQL Server 2025 Docker image: https://mcr.microsoft.com/en-us/product/mssql/server/about

# About the Author

![Çağlar Özenç: Founder, Microsoft Data Platform MVP {w=2.0}](../assets/founder.jpg)

**Çağlar Özenç**, Founder and **Microsoft Data Platform MVP**.

I have spent years working with SQL Server and data platforms: performance tuning, disaster recovery, backup and high availability are my core focus. DMC Bilgi Teknolojileri, the company I founded, has delivered hundreds of data projects across the public and private sectors over more than 15 years of field experience, managing databases with proactive consulting and 24/7 support. I wrote this book by testing what I have learned in the field directly on SQL Server 2025.

**Personal site:** [caglarozenc.com](https://caglarozenc.com)

**Contact:** [dmcteknoloji.com](https://dmcteknoloji.com) · +90 212 945 61 66 · info@dmcteknoloji.com

---

*I validated the examples on a live SQL Server 2025 instance myself; verify exact syntax against your installed build and the official docs, preview features may change before GA.*
