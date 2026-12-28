# Domain 2: Secure, optimize, deploy (35-40 %)

[↑ Tracker](00_Tracker.md) · [Cram sheet](01_Must_Know_Cram.md) · [← Domain 1](02_Domain1_Design_Develop.md) · [Domain 3 →](04_Domain3_AI.md) · [All Domain 2 questions](../DUMPS/DP800_Questions_2_Secure_Optimize_Deploy.md)

"Seen" = in your question files. "Could also ask" = my suggested variants.

```
Domain 2
├── 1 Security: encrypt, mask, filter, permit, audit
├── 2 Identity and secrets
├── 3 Transactions, blocking, deadlocks
├── 4 Performance tools and service tiers
├── 5 CI/CD with SQL Database Projects and Git
├── 6 Data API builder
└── 7 Change handling and monitoring
```

---

## 1. Security

> 📂 **SQL / T-SQL notes:** [SQL Server security](../../../../TOOLS/SQL_Server/08_Operations/Security/_index.md) · [TDE vs application encryption](../../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/TDE_vs_Application_Encryption.md) · [Access control and auditing](../../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/Database_Access_Control_and_Auditing.md)

```
Who must not see what?
├── DBA / cloud operator must not read ........ Always Encrypted (encrypted in the client)
├── files / backups stolen ..................... TDE (at rest, engine sees plaintext)
├── on the network ............................. TLS
├── show part of a value ....................... Dynamic Data Masking
├── only my rows ............................... Row-Level Security
└── not these columns / tables ................. GRANT / DENY
```

| Feature | Engine sees plaintext? | Query changes? | Weak point |
|---|---|---|---|
| Always Encrypted | No | driver setting | limited operations |
| Column encryption (keys in DB) | Yes | yes, encrypt/decrypt calls | admins can decrypt |
| TDE | Yes | none | does not hide from users |
| DDM | Yes | none | values can be guessed with `WHERE` |
| RLS | Yes | none | admins can change the policy |

### Always Encrypted

```
Column Master Key (Key Vault / cert store / HSM)
   └── protects Column Encryption Key (stored encrypted in DB)
          └── encrypts the column
                 ├── deterministic: =, IN, join, GROUP BY, index
                 ├── randomized:    nothing, most secure
                 └── + secure enclaves: range and LIKE on randomized
```

### Dynamic Data Masking

| Function | Result |
|---|---|
| `default()` | `xxxx`, `0`, 1900-01-01 |
| `email()` | `aXXX@XXXX.com` |
| `random(a,b)` | random number in range |
| `partial(prefix, "pad", suffix)` | `partial(0,"XXX-XXX-",4)` → `XXX-XXX-5309` |
| `datetime("Y")` | masks a date part |

`UNMASK` (grantable per database, schema, table, column) and `CONTROL` see real values. Someone unexpectedly sees data → check role membership for `UNMASK`.

### Row-Level Security

```sql
CREATE FUNCTION Security.fn_Tenant(@TenantID int)
RETURNS TABLE WITH SCHEMABINDING AS RETURN
  SELECT 1 AS ok WHERE @TenantID = CAST(SESSION_CONTEXT(N'TenantID') AS int);
GO
CREATE SECURITY POLICY Security.TenantPolicy
  ADD FILTER PREDICATE Security.fn_Tenant(TenantID) ON dbo.Orders,
  ADD BLOCK  PREDICATE Security.fn_Tenant(TenantID) ON dbo.Orders AFTER INSERT
  WITH (STATE = ON);
```
`FILTER` hides rows from reads, updates and deletes. `BLOCK` stops writing rows you may not have.

### Permissions

```
principal (user / role / Entra group)  +  GRANT | DENY | REVOKE  +  securable (server → db → schema → object → column)
```
`DENY` beats `GRANT` (exception: a column `GRANT` still beats a table `DENY`). `REVOKE` only removes a grant or deny.

### Auditing

| Where | How |
|---|---|
| Azure SQL | server-level policy covers current and future databases; destinations Storage, Log Analytics (KQL alerts), Event Hubs |
| Tamper-proof retention | immutable blob storage |
| Fabric activity (workspace level) | Microsoft Purview audit log |
| Fabric SQL database | Manage SQL Auditing; read with `sys.fn_get_audit_file_v2` |

Defender for Databases = threat alerts (SQL injection, unusual access); Vulnerability Assessment = weak-configuration scan.

| Asked like this (Seen) | Answer |
|---|---|
| Admins must never read SSN, exact-match only | Always Encrypted, deterministic, CMK in Key Vault |
| Range and pattern search on encrypted column | secure enclaves |
| Managers see only their region | RLS filter predicate |
| Multitenant app with shared login | RLS on `SESSION_CONTEXT` |
| All columns except two | column-level `DENY` |
| One group can read one table | `GRANT` to group, `DENY` others |
| Role reads one table only | `GRANT SELECT ON dbo.Customers` |
| Audit all server databases with alerts | server-level auditing to Log Analytics |

| Could also ask | Answer |
|---|---|
| Protect backups and files | TDE |
| Stop users inserting other tenants' rows | RLS block predicate |
| Private access, no public internet | private endpoint |

---

## 2. Identity and secrets

> 📂 **SQL / T-SQL notes:** [Managed identity](../../../../TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/managed_identity.md) · [Database scoped credential](../../../../TOOLS/SQL_Server/08_Operations/Security/create_database_scoped_credential_transact_sq/_index.md)

```
App or service → SQL / AI endpoint
├── Managed identity (best: no secret, auto-rotated)
│     system-assigned: dies with the resource
│     user-assigned:   reusable across resources
├── Entra user / group  (people)
├── Service principal + secret (needs Key Vault)
└── SQL login + password (avoid)
```

```sql
CREATE USER [my-function-app] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [my-function-app];
```
Connection string: `Authentication=Active Directory Default` (or `…Managed Identity`), no user or password.

| Asked like this (Seen) | Answer |
|---|---|
| Function has identity but cannot connect | create the database user and add a role |
| Secret in pipeline YAML | Key Vault + variable group |
| API only for approved service principals | Entra app registration + security group |
| Move .NET app to passwordless | enable identity, create user, change connection string |

---

## 3. Transactions, blocking, deadlocks

> 📂 **SQL / T-SQL notes:** [Blocking](../../../../TOOLS/SQL_Server/05_Concurrency/Blocking_Analysis/_index.md) · [Deadlocks](../../../../TOOLS/SQL_Server/05_Concurrency/Deadlocks/_index.md) · [Isolation and row versioning](../../../../TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/_index.md) · [Lock escalation](../../../../TOOLS/SQL_Server/05_Concurrency/Lock_Escalation/_index.md) · [Optimistic concurrency](../../../../01_Databases_and_SQL/Transactions_and_Concurrency/ACID_Transactions/Lock_Holding_and_Optimistic_Concurrency.md)

| Isolation | Dirty | Non-repeatable | Phantom | Readers block writers? |
|---|---|---|---|---|
| READ UNCOMMITTED (`NOLOCK`) | yes | yes | yes | no |
| READ COMMITTED (locking) | no | yes | yes | yes |
| **RCSI** (Azure SQL default) | no | yes | yes | no, per **statement** snapshot |
| REPEATABLE READ | no | no | yes | yes |
| SNAPSHOT | no | no | no | no, per **transaction** snapshot |
| SERIALIZABLE | no | no | no | yes, most |

```
Stable view needed?
├── one statement ................. RCSI is enough
├── several queries, no blocking .. SNAPSHOT
└── lock the rows I read .......... REPEATABLE READ / SERIALIZABLE
```

```
Blocking                                Deadlock (error 1205)
A holds lock → B waits                  A waits for B, B waits for A
find: sys.dm_exec_requests              SQL kills one (the victim)
      WHERE blocking_session_id > 0     fix: same table order, short transactions,
head blocker often "sleeping" with      indexes, retry logic
an open transaction → commit / KILL
```

| Asked like this (Seen) | Answer |
|---|---|
| Reports must not block writers, stable view | SNAPSHOT |
| Several totals from one committed state | SNAPSHOT transaction |
| Same value must not change during the report | REPEATABLE READ (the files' answer; SNAPSHOT also does this, so read the options) |
| Find who blocks the report | `blocking_session_id` |
| Sleeping session with open transaction | that is the head blocker |
| Two procedures deadlock | update tables in the same order |

---

## 4. Performance and tiers

> 📂 **SQL / T-SQL notes:** [Query Store](../../../../TOOLS/SQL_Server/04_Query_Processing/Query_Store/_index.md) · [Automatic tuning](../../../../TOOLS/SQL_Server/04_Query_Processing/Automatic_Tuning/_index.md) · [Seeks, scans, lookups](../../../../TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/Seeks_Scans_and_Lookups/_index.md) · [Reading execution plans](../../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Reading_Execution_Plans.md) · [DMVs](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/_index.md) · [Wait statistics](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Wait_Statistics/_index.md) · [Index DMVs](../../../../TOOLS/SQL_Server/02_Indexing/Index_Analysis_DMVs/_index.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](../DETAILED_NOTES/09_Index_Walkthrough.md)

```
Question about performance
├── happening NOW ............... DMVs (dm_exec_requests) · Fabric Performance Dashboard
├── changed over time / plan .... Query Store (regressed queries, force plan)
├── Azure portal top consumers .. Query Performance Insight
├── one query's steps ........... execution plan (estimated | actual)
└── app + database together ..... Application Insights + Log Analytics
```

| Plan symptom | Fix |
|---|---|
| Key lookup, many reads | covering index with `INCLUDE` |
| Table or clustered scan | index the filter column |
| Estimates far from actual | update statistics |
| Function on column | make it sargable |
| Big aggregation scan | columnstore |

Automatic tuning: force last good plan, create and drop indexes.
Join types: nested loops (small + indexed), merge (both sorted), hash (large, unsorted).

| Tier | Choose when | Latency / size |
|---|---|---|
| General Purpose | normal workloads | 5-10 ms |
| Business Critical | low latency, free read replica, In-Memory OLTP | 1-2 ms |
| Hyperscale | very large or fast-growing | 100 TB+ |
| Serverless | idle periods, auto-pause | pay per use |

| Asked like this (Seen) | Answer |
|---|---|
| Too many round trips | QPI, custom view, metric = execution count |
| Slower since Tuesday's release | Query Store regressed queries |
| Slow queries + app exceptions, 90 days | diagnostic settings → Log Analytics + App Insights |
| 6 TB growing 1 TB a year | Hyperscale |
| Low I/O latency + free read replica | Business Critical |

---

## 5. CI/CD with SQL Database Projects

> 📂 **SQL / T-SQL notes:** [sqlpackage](../../../../TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/sqlpackage_with_data_in_parquet_files/_index.md) · [Schema migration strategy](../../../../01_Databases_and_SQL/Database_Operations/Migrations/Concurrent_Index_Builds/Schema_Migration_Strategy.md) · [Development standards](../../../../TOOLS/SQL_Server/08_Operations/Development_Standards/_index.md)

```
.sql files + .sqlproj (SDK style: Microsoft.Build.Sql)
   │  dotnet build          validates references, makes .dacpac
   │  tests                 tSQLt / SSDT unit → then integration on a test database
   │  approval              environment check, branch policy
   └─ sqlpackage /Action:Publish   (or azure/sql-action in GitHub)
```

| sqlpackage action | Does |
|---|---|
| `Publish` | apply dacpac to database |
| `Extract` | database → dacpac |
| `Script` | generate the T-SQL only |
| `DeployReport` | list what publish would change |
| `DriftReport` | changes made directly in the database since it was registered |
| `Export` / `Import` | bacpac (schema + data) |

| Publish setting | Effect |
|---|---|
| `BlockOnPossibleDataLoss` | stop if data could be lost |
| `DropObjectsNotInSource` | delete extra objects (dangerous) |

```
Schema drift found
├── see it ........ DriftReport / Schema Compare
├── keep it ....... "Update project from database" → commit → PR
└── remove it ..... publish the project over it
```

### Git

```bash
git checkout -b feature/add-column1     # before editing
git commit -am "Add Column1"
git push origin feature/add-column1     # then open a PR
# conflict: bring main in, keep BOTH changes, build, push
git fetch origin && git merge origin/main
```

| Control | Tool |
|---|---|
| Required reviewers by folder | Azure DevOps branch policy auto-reviewer · GitHub `CODEOWNERS` |
| Build must pass on PR | build validation / required status check |
| Manual approval before production | environment approval check |
| Production-only identity | service connection scoped to production |

| Asked like this (Seen) | Answer |
|---|---|
| New `NOT NULL` column fails on existing rows | add `DEFAULT` (+ post-deploy script) |
| Check the project compiles | `dotnet build` |
| Same reference rows in every environment | post-deployment `MERGE` |
| Test a procedure in isolation | tSQLt in build; integration after deploy |
| Expected error should pass the test | `ExpectedSqlException` with severity and state |
| New table not deployed | file not included in the project / build |
| Build once, release many | publish the dacpac as a pipeline artifact |
| CI in GitHub | `sqlpackage` publish to test DB, then `dotnet test` |
| Someone changed production by hand | `DriftReport` |
| First step for source control | initialise repository and commit |

---

## 6. Data API builder (DAB)

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

```
dab-config.json
├── data-source      database-type, connection-string: @env('X')
├── runtime          rest, graphql (allow-introspection), host (mode, cors, auth),
│                    cache, pagination (default-page-size, max-page-size), telemetry
└── entities
    └── Product
        ├── source        object + type: table | view | stored-procedure
        ├── permissions   role → actions (create, read, update, delete | execute),
        │                 fields include/exclude, policy (row filter)
        ├── mappings      column → exposed name
        ├── rest          enabled, path, methods
        ├── graphql       type { singular, plural }, operation: query | mutation
        ├── relationships cardinality, target.entity, link fields
        └── cache         enabled, ttl-seconds, level: L1 | L1L2
```

```bash
dab init --database-type mssql --connection-string "@env('SQL_CONNECTION_STRING')"
dab add Product --source dbo.Product --permissions "anonymous:read"
dab update Product --relationship category --target.entity Category --cardinality one
dab start
```

REST query options: `$select` `$filter` `$orderby` `$first` `$after`.
GraphQL: `items`, `filter`, `orderBy`, `first`, `after`, `hasNextPage`, `endCursor`.

| Asked like this (Seen) | Answer |
|---|---|
| 100 rows when no size given | `default-page-size` = 100 |
| Client cannot filter or sort | enable filtering and sorting on the request |
| Product → Category in one query | relationship |
| Path `/orders`, GET and POST only | `rest.path` + `rest.methods` |
| Separate dev and prod files | `DAB_ENVIRONMENT` |
| No credential in the file | `@env` + managed identity connection string |
| Behind Static Web Apps | provider `StaticWebApps`, set CORS origin |
| GraphQL names differ from columns | `mappings` + `graphql.type` |
| Read-only REST and GraphQL in Container Apps | DAB with `read` permission only |
| Cache one minute across instances | `ttl-seconds: 60`, `level: L1L2` |
| Submit order through a procedure | stored-procedure entity as GraphQL mutation |

Azure API Management can also expose a synthetic GraphQL API with resolvers (one question uses this).

---

## 7. Handling data changes and monitoring

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

| Option | Gives | Old values? | Push or pull | Pick when |
|---|---|---|---|---|
| Change Tracking | changed keys | no | pull | light sync |
| CDC | change tables from the log | yes | pull | history, downstream pipeline |
| CES | events to Event Hubs | yes | push | real-time streaming |
| Azure Functions SQL trigger | runs your code (uses Change Tracking) | no | triggered | custom logic |
| Logic Apps | low-code workflow | no | polls | simple automation |
| Table trigger | runs inside the transaction | yes | immediate | tiny, local actions |
| Temporal | history in the database | yes | query | point-in-time |

```sql
ALTER DATABASE db SET CHANGE_TRACKING = ON;
ALTER TABLE dbo.ToDo ENABLE CHANGE_TRACKING;
EXEC sys.sp_cdc_enable_db;
EXEC sys.sp_cdc_enable_table @source_schema=N'dbo', @source_name=N'Orders', @role_name=NULL;
```
CDC is not available on Basic or S0-S2.

| Asked like this (Seen) | Answer |
|---|---|
| Sync keys every 15 minutes, lightest | Change Tracking |
| Before and after values, app unchanged | CDC |
| Function fires on table changes | enable change tracking on database and table |
| App Insights data in a workspace and exported | workspace-based App Insights + diagnostic setting |

---

## Extra points

Fuller explanations: [security](../DETAILED_NOTES/03_D2_Security.md) · [performance](../DETAILED_NOTES/04_D2_Performance_Transactions.md) · [CI/CD, DAB, monitoring](../DETAILED_NOTES/05_D2_CICD_DAB_Change_Monitoring.md)

### Secure endpoints (model, REST, GraphQL, MCP)

```
identity (managed identity) → stored credential → permission → private network → minimum exposure
```

| Endpoint | Key control |
|---|---|
| Model | managed identity + `EXECUTE` on external model |
| REST / GraphQL | DAB roles, field exclude, row policy; introspection off |
| MCP | least-privilege user, read-only tools, no secrets in config |

| Point | Remember |
|---|---|
| Ownership chain | same owner: `EXECUTE` on the procedure is enough; dynamic SQL breaks it |
| Rotate column master key | re-wraps the key; data is not re-encrypted |
| Private endpoint | also disable public network access |
| Query Store hint | change a plan without changing code |
| `sys.dm_exec_requests` | who is blocking (`blocking_session_id`) |
| `LCK_M_*` / `PAGEIOLATCH_*` | blocking / disk reads |
| `PUT` / `PATCH` | replace item / change sent fields |
| DAB stored procedure default | REST `POST`, GraphQL mutation |
| `__$operation` | 1 delete, 2 insert, 3 before, 4 after |
| `tSQLt.FakeTable` | test without real data or constraints |
| Logs to Log Analytics | require a diagnostic setting |
