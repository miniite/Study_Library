---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/09_Best_practices"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Best practices

[← Remarks](<08_Remarks.md>) · [Examples →](<10_Examples.md>) · section 9/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use a batching technique

If you have to send a set of rows to a REST endpoint, for example to an Azure Function or to an event hub, it's recommended to batch the rows into a single JSON document, to avoid the HTTPS call overhead for each row sent. This can be done using the `FOR JSON` statement, for example:

```sql
-- create the payload
DECLARE @payload AS NVARCHAR (MAX);

SET @payload = (SELECT [object_id],
                       [name],
                       [column_id]
                FROM sys.columns
                FOR JSON AUTO);

-- invoke the REST endpoint
DECLARE @retcode AS INT, @response AS NVARCHAR (MAX);

EXECUTE
    @retcode = sp_invoke_external_rest_endpoint
    @url = '<REST_endpoint>',
    @payload = @payload,
    @response = @response OUTPUT;

-- return the result
SELECT @retcode,
       @response;
```
