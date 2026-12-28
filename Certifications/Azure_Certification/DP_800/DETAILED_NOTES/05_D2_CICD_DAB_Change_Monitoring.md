# D2-C. CI/CD, Data API builder, change handling, monitoring

[Index](00_Index.md) · [← Performance](04_D2_Performance_Transactions.md) · [Next: Models and embeddings →](06_D3_Models_Embeddings.md) · [Short notes](../SHORT_NOTES/03_Domain2_Secure_Optimize_Deploy.md)

---

## 1. SQL Database Project

> 📂 **SQL / T-SQL notes:** [sqlpackage](../../../../TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/sqlpackage_with_data_in_parquet_files/_index.md) · [Schema migration strategy](../../../../01_Databases_and_SQL/Database_Operations/Migrations/Concurrent_Index_Builds/Schema_Migration_Strategy.md)

```xml
<Project Sdk="Microsoft.Build.Sql/<version>">
  <PropertyGroup>
    <Name>SalesDb</Name>
    <DSP>Microsoft.Data.Tools.Schema.Sql.SqlAzureV12DatabaseSchemaProvider</DSP>
  </PropertyGroup>
  <ItemGroup>
    <PreDeploy Include="Scripts/Pre.sql" />
    <PostDeploy Include="Scripts/Post.sql" />
  </ItemGroup>
</Project>
```
SDK style includes every `.sql` file by default; `DSP` sets the target platform. One object per file keeps merges small.

```
publish order:  pre-deploy script → generated schema changes → post-deploy script
```
Deployment is state based: the dacpac describes the wanted schema and sqlpackage works out the difference. Scripts run every time, so make them idempotent.

| Build error | Cause |
|---|---|
| Unresolved reference | missing object or missing database reference |
| Publish blocked for data loss | column drop or narrowing; migrate data first |

---

## 2. Testing

> 📂 **SQL / T-SQL notes:** [Development standards](../../../../TOOLS/SQL_Server/08_Operations/Development_Standards/_index.md)

```
Unit          one object, fake dependencies      fast, every build
Integration   real tables, deployed database     after publish
```

| tSQLt | Does |
|---|---|
| `tSQLt.NewTestClass` | schema that groups tests |
| `tSQLt.FakeTable` | empty copy without constraints |
| `tSQLt.ApplyConstraint` | put one constraint back to test it |
| `tSQLt.SpyProcedure` | record calls instead of running a procedure |
| `tSQLt.AssertEquals` / `AssertEqualsTable` | compare value / result set |
| `tSQLt.ExpectException` | test passes only if the error occurs |

tSQLt needs CLR enabled. Reference data: idempotent `MERGE` in post-deploy; leave out `WHEN NOT MATCHED BY SOURCE THEN DELETE` unless removal is intended.

---

## 3. Pipeline

> 📂 **SQL / T-SQL notes:** [sqlpackage](../../../../TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/sqlpackage_with_data_in_parquet_files/_index.md) · [Schema migration strategy](../../../../01_Databases_and_SQL/Database_Operations/Migrations/Concurrent_Index_Builds/Schema_Migration_Strategy.md)

```
PR ──► build + unit tests (required check) ──► review (CODEOWNERS / reviewers)
   merge ──► publish dacpac artifact
          ──► deploy TEST → integration tests
          ──► approval ──► deploy PROD (same artifact)
```

```yaml
# GitHub Actions outline
permissions:
  id-token: write          # federated sign-in, no stored secret
  contents: read
steps:
  - uses: actions/checkout@v4
  - run: dotnet build ./SalesDb.sqlproj -c Release
  - uses: azure/login@v2
    with: { client-id: ..., tenant-id: ..., subscription-id: ... }
  - uses: azure/sql-action@v2
    with:
      connection-string: ${{ secrets.SQL_CONNECTION }}   # Entra auth, no password
      path: ./bin/Release/SalesDb.dacpac
      action: publish
```

| Secret store | Platform |
|---|---|
| Key Vault-linked variable group, `AzureKeyVault@2` task | Azure DevOps |
| Environment secrets, OpenID Connect to Azure | GitHub |

---

## 4. Data API builder in detail

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

```json
{
  "data-source": { "database-type": "mssql", "connection-string": "@env('SQL_CONN')" },
  "runtime": {
    "rest":    { "enabled": true, "path": "/api" },
    "graphql": { "enabled": true, "path": "/graphql", "allow-introspection": false },
    "host":    { "mode": "production" }
  },
  "entities": {
    "Product": {
      "source": { "object": "dbo.Product", "type": "table" },
      "permissions": [
        { "role": "anonymous", "actions": [ "read" ] },
        { "role": "authenticated", "actions": [
            { "action": "read",
              "fields": { "exclude": [ "Cost" ] },
              "policy": { "database": "@item.IsActive eq true" } } ] }
      ]
    }
  }
}
```

| REST verb | Action |
|---|---|
| `GET` | read |
| `POST` | insert |
| `PUT` | replace the item (omitted nullable fields become null) |
| `PATCH` | change only the sent fields |
| `DELETE` | delete |

| Detail | Fact |
|---|---|
| Item URL | `/api/Product/ProductID/5` |
| View or table without a primary key | declare key fields on the entity |
| Stored procedure | default REST method `POST`, default GraphQL operation `mutation`; set `get` / `query` for reads |
| Paging | cursor based (`$after`), not offset |
| Role selection | `X-MS-API-ROLE` request header |
| REST or GraphQL? | REST: simple CRUD, HTTP caching · GraphQL: pick fields, nested data in one call |

---

## 5. Change handling

> 📂 **SQL / T-SQL notes:** not covered in the SQL / T-SQL folders.

| | Change Tracking | CDC |
|---|---|---|
| Records | which key changed, last operation | every change with column values |
| Operation codes | `SYS_CHANGE_OPERATION`: I, U, D | `__$operation`: 1 delete, 2 insert, 3 update before, 4 update after |
| Read with | `CHANGETABLE(CHANGES ...)` | `cdc.fn_cdc_get_all_changes_<instance>` + LSN range |
| Position marker | version number | LSN |

```sql
SELECT ct.ToDoID, ct.SYS_CHANGE_OPERATION, t.*
FROM CHANGETABLE(CHANGES dbo.ToDo, @last) ct
LEFT JOIN dbo.ToDo t ON t.ToDoID = ct.ToDoID;     -- LEFT: deleted rows are gone
```
If `@last` is older than `CHANGE_TRACKING_MIN_VALID_VERSION(OBJECT_ID('dbo.ToDo'))`, do a full resync. CDC capture runs through SQL Agent on SQL Server and Managed Instance; Azure SQL Database runs it for you.

Change Event Streaming (CES) pushes changes to Azure Event Hubs. It is newer and was rolling out in preview, so check availability for your platform.

---

## 6. Monitoring

> 📂 **SQL / T-SQL notes:** [DMVs](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/_index.md) · [Wait statistics](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Wait_Statistics/_index.md) · [Index DMVs](../../../../TOOLS/SQL_Server/02_Indexing/Index_Analysis_DMVs/_index.md)

```
SQL database ──diagnostic settings──► Log Analytics ──KQL──► alerts, workbooks
application ──Application Insights──► same workspace (end-to-end trace)
platform metrics ──► Azure Monitor metrics (near real time)
```
No logs arrive until a diagnostic setting is created.

```kusto
AzureDiagnostics
| where Category == "Deadlocks" and TimeGenerated > ago(24h)
| summarize count() by Resource
```
Common categories: `QueryStoreRuntimeStatistics`, `QueryStoreWaitStatistics`, `Errors`, `Timeouts`, `Blocks`, `Deadlocks`, `SQLInsights`.
