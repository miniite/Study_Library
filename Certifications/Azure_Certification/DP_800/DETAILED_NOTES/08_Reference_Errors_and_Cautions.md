# Reference: error numbers, scenario lookup, claims to distrust

[Index](00_Index.md) · [← Search and RAG](07_D3_Search_RAG.md)

## Error numbers

| Msg | Meaning |
|---|---|
| 229 | permission denied |
| 515 | NULL into a `NOT NULL` column |
| 530 | recursion limit reached |
| 547 | foreign key or check violation |
| 1205 | deadlock victim |
| 2601 / 2627 | duplicate key (unique index / constraint) |
| 3960 | snapshot update conflict |
| 13608 | JSON path not found (strict) |
| 13609 | invalid JSON |

## Scenario lookup

| Phrase in the question | Think |
|---|---|
| no application change, fix a plan | Query Store hint or forced plan |
| callers may run the procedure but not read the table | ownership chaining |
| no stored secret in the pipeline | OpenID Connect / service connection with federation |
| not reachable from the internet | private endpoint + public access disabled |
| session value must not be overwritten | `sp_set_session_context` with `@read_only = 1` |
| replace whole item vs change one field | `PUT` vs `PATCH` |
| sync marker too old | `CHANGE_TRACKING_MIN_VALID_VERSION` → full resync |
| deleted rows missing after sync query | `LEFT JOIN` from `CHANGETABLE` |
| test without real data or constraints | `tSQLt.FakeTable` |
| changed model | re-embed all rows |

## Claims to distrust

Found in third-party study material while building these notes:

| Claim | Correction |
|---|---|
| `PREDICT` creates embeddings from an external model | use `AI_GENERATE_EMBEDDINGS`; `PREDICT` scores models in the database |
| Azure Functions SQL trigger uses CDC | it uses **Change Tracking** |
| Regex functions exist only in Fabric and Azure SQL | SQL Server 2025 has them too |
| Change Event Streaming is Fabric only | it is a SQL Server 2025 / Azure SQL feature streaming to Event Hubs |
| Compatibility level 160 is the newest | 170 is |
| `READ UNCOMMITTED` is the default isolation | `READ COMMITTED` is |

Preview status and version support change often. When a question depends on them, check Microsoft Learn.
