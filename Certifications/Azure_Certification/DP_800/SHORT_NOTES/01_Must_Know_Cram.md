# DP-800: must-know sheet (read this last)

[↑ Tracker](00_Tracker.md) · [Domain 1](02_Domain1_Design_Develop.md) · [Domain 2](03_Domain2_Secure_Optimize_Deploy.md) · [Domain 3](04_Domain3_AI.md)

Only the items that come back again and again in the question files.

## 1. The one decision tree

```
What is the question asking for?
│
├─ STORE data
│   ├─ history "as of" a date ............. Temporal table
│   ├─ prove nobody tampered .............. Ledger table
│   ├─ latch contention / extreme OLTP .... Memory-optimized
│   ├─ data stays outside SQL ............. External table
│   ├─ many-hop relationships ............. Graph (node + edge, MATCH)
│   └─ big scans and aggregates ........... Columnstore
│
├─ PROTECT data
│   ├─ admins must never see it ........... Always Encrypted
│   ├─ hide part of a value ............... Dynamic Data Masking
│   ├─ hide some ROWS ..................... Row-Level Security
│   ├─ hide some COLUMNS .................. DENY / GRANT on columns
│   └─ no password anywhere ............... Managed identity
│
├─ DETECT changes
│   ├─ which keys changed (light) ......... Change Tracking
│   ├─ old and new values ................. CDC
│   ├─ push to Event Hubs ................. CES
│   ├─ run code on change ................. Azure Functions SQL trigger
│   └─ log CREATE/ALTER/DROP .............. DDL trigger
│
└─ SEARCH data
    ├─ exact word, code, phrase ........... Full-text
    ├─ meaning, other wording ............. Vector
    ├─ both ............................... Hybrid + RRF
    ├─ answer in natural language ......... RAG
    └─ typo-tolerant name match ........... EDIT_DISTANCE / JARO_WINKLER
```

## 2. Top pairs that get swapped

| Pair | Pick the first when | Pick the second when |
|---|---|---|
| `VECTOR_SEARCH` / `VECTOR_DISTANCE` | large table, speed (approximate, uses index) | small or pre-filtered set, must be the true nearest (exact) |
| Inline TVF / multi-statement TVF | one `SELECT` | needs a table variable and several steps |
| Change Tracking / CDC | only "which rows" | need the column values |
| `CONTAINS` / `FREETEXT` | precise word, phrase, `FORMSOF` | loose meaning of the phrase |
| `CONTAINS` / `CONTAINSTABLE` | filter only | need `KEY` + `RANK` to order |
| `JSON_VALUE` / `JSON_QUERY` | one scalar | object or array |
| `RANK` / `DENSE_RANK` | gaps after ties | no gaps |
| SNAPSHOT / RCSI | whole **transaction** sees one version | each **statement** sees a fresh version |
| Deterministic / randomized | need `=`, joins, `GROUP BY` | strongest protection, no lookups |
| RAG / fine-tuning | facts change, cite sources | fixed style, tone, format |
| SEQUENCE / IDENTITY | shared across tables, cycle, value before insert | one table, simple |

## 3. Lines to memorise

**Database objects**
- PK = unique + not null, clustered by default. UNIQUE = one `NULL`. CHECK passes on `UNKNOWN` (NULL).
- `DEFAULT (NEXT VALUE FOR seq)` = automatic number, still overridable.
- JSON filter slow → computed column with `JSON_VALUE` + index (or a JSON index on the `json` type).
- Never wrap an indexed or partitioning column in a function.

**Security and concurrency**
- RLS = inline TVF `WITH SCHEMABINDING` + `CREATE SECURITY POLICY` (FILTER = read, BLOCK = write).
- Calling `sp_invoke_external_rest_endpoint` needs `EXECUTE ANY EXTERNAL ENDPOINT`.
- Managed identity still needs `CREATE USER [name] FROM EXTERNAL PROVIDER` + a role.
- Azure SQL default isolation = READ COMMITTED with `READ_COMMITTED_SNAPSHOT ON`.
- Deadlock 1205 → touch tables in the same order in every procedure.

**Delivery**
- `dotnet build` → `.dacpac`; `sqlpackage /Action:Publish` deploys; `DriftReport` finds manual changes.
- Reference data → post-deployment script with `MERGE`.
- Secrets → Key Vault or GitHub secrets, never YAML.
- DAB: connection string `@env('NAME')`; environment file picked by `DAB_ENVIRONMENT`.

**AI**
- External model = metadata about an endpoint, not the model itself.
- Embed text that has meaning; keep IDs, prices and dates as filter columns.
- Cosine = angle; euclidean = needs comparable (normalized) lengths.
- RRF score = Σ 1/(60 + rank).
- REST from T-SQL: answer is at `$.result.choices[0].message.content`.
- Copilot standards for the whole team → `.github/copilot-instructions.md`.

## 4. Traps in the wording

| If you read… | Think… |
|---|---|
| "least administrative effort" | built-in feature, not custom code |
| "without modifying the application" | database side: RLS, trigger, CDC, view, DDM |
| "without modifying queries" | RLS or DDM |
| "least privilege" | grant on the object, not the schema or database |
| "even administrators" | Always Encrypted, not TDE or masking |
| "lightest overhead" | Change Tracking |
| "true top 10" / "exact" | `VECTOR_DISTANCE` |
| "synonyms **and** exact IDs" | hybrid + RRF |
| "currently running" | DMVs / Performance Dashboard |
| "over the past week" | Query Store |

## 5. Exam facts

~60 questions, 100 minutes, pass 700/1000 (scaled), Microsoft Learn available with the timer running. Details: [exam overview](../01_Exam_Overview_Format_and_Scoring.md).

## Three more pairs

- `AI_GENERATE_EMBEDDINGS` makes embeddings; `PREDICT` scores a stored model.
- Private endpoint adds a private path; disabling public access closes the public one.
- Query Store hint changes the plan; no application change needed.
