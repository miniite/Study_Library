---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sql_execution_tutorial/02_Step_1_Execute_a_SQL_statement_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statement Execution API: Run SQL on warehouses - Step 1: Execute a SQL statement and save the data result as JSON

[← Prerequisites](<01_Prerequisites.md>) · [Step 2: Get a statement's current execution status and data result as JSON →](<03_Step_2_Get_a_statement_s_current_e.md>) · section 2/6 of [Statement Execution API: Run SQL on warehouses](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use the SQL Statement Execution API in Databricks SQL with this hands-on tutorial.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run the following command, which does the following:

1. Uses the specified SQL warehouse, along with the specified token if you are using `curl`, to query for three columns from the first two rows of the `lineitem` table in the `tcph` schema within the `samples` catalog.
2. Saves the response payload in JSON format in a file named `sql-execution-response.json` within the current working directory.
3. Prints the contents of the `sql-execution-response.json` file.
4. Sets a local environment variable named `SQL_STATEMENT_ID`. This variable contains the ID of the corresponding SQL statement. You can use this SQL statement ID for getting information about that statement later as needed, which is demonstrated in Step 2. You can also view this SQL statement and get its statement ID from the [query history](<../../09_Data_warehousing/query_history.md>) section of the Databricks SQL console, or by calling the [Query History API](https://docs.databricks.com/api/workspace/queryhistory).
5. Sets an additional local environment variable named `NEXT_CHUNK_EXTERNAL_LINK` that contains an API URL fragment for getting the next chunk of JSON data. If the response data is too large, the Databricks SQL Statement Execution API provides the response in chunks. You can use this API URL fragment for getting the next chunk of data, which is demonstrated in Step 2. If there is no next chunk, then this environment variable is set to `null`.
6. Prints the values of the `SQL_STATEMENT_ID` and `NEXT_CHUNK_INTERNAL_LINK` environment variables.

### Databricks CLI

```bash
databricks api post /api/2.0/sql/statements \
--profile <profile-name> \
--json '{
  "warehouse_id": "'"$DATABRICKS_SQL_WAREHOUSE_ID"'",
  "catalog": "samples",
  "schema": "tpch",
  "statement": "SELECT l_orderkey, l_extendedprice, l_shipdate FROM lineitem WHERE l_extendedprice > :extended_price AND l_shipdate > :ship_date LIMIT :row_limit",
  "parameters": [
    { "name": "extended_price", "value": "60000", "type": "DECIMAL(18,2)" },
    { "name": "ship_date", "value": "1995-01-01", "type": "DATE" },
    { "name": "row_limit", "value": "2", "type": "INT" }
  ]
}' \
> 'sql-execution-response.json' \
&& jq . 'sql-execution-response.json' \
&& export SQL_STATEMENT_ID=$(jq -r .statement_id 'sql-execution-response.json') \
&& export NEXT_CHUNK_INTERNAL_LINK=$(jq -r .result.next_chunk_internal_link 'sql-execution-response.json') \
&& echo SQL_STATEMENT_ID=$SQL_STATEMENT_ID \
&& echo NEXT_CHUNK_INTERNAL_LINK=$NEXT_CHUNK_INTERNAL_LINK
```

Replace `<profile-name>` with the name of your Azure Databricks [configuration profile](<../config_profiles.md>) for authentication.

### curl

```bash
curl --request POST \
https://${DATABRICKS_HOST}/api/2.0/sql/statements/ \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}" \
--header "Content-Type: application/json" \
--data '{
  "warehouse_id": "'"$DATABRICKS_SQL_WAREHOUSE_ID"'",
  "catalog": "samples",
  "schema": "tpch",
  "statement": "SELECT l_orderkey, l_extendedprice, l_shipdate FROM lineitem WHERE l_extendedprice > :extended_price AND l_shipdate > :ship_date LIMIT :row_limit",
  "parameters": [
    { "name": "extended_price", "value": "60000", "type": "DECIMAL(18,2)" },
    { "name": "ship_date", "value": "1995-01-01", "type": "DATE" },
    { "name": "row_limit", "value": "2", "type": "INT" }
  ]
}' \
--output 'sql-execution-response.json' \
&& jq . 'sql-execution-response.json' \
&& export SQL_STATEMENT_ID=$(jq -r .statement_id 'sql-execution-response.json') \
&& export NEXT_CHUNK_INTERNAL_LINK=$(jq -r .result.next_chunk_internal_link 'sql-execution-response.json') \
&& echo SQL_STATEMENT_ID=$SQL_STATEMENT_ID \
&& echo NEXT_CHUNK_INTERNAL_LINK=$NEXT_CHUNK_INTERNAL_LINK
```

In the preceding request:

- Parameterized queries consist of each query parameter's name preceded by a colon (for example, `:extended_price`) with a matching `name` and `value` object in the `parameters` array. An optional `type` can also be specified, with the default value of `STRING` if not specified.

  Warning

  Databricks strongly recommends that you use parameters as a best practice for your SQL statements.

  If you use the Databricks SQL Statement Execution API with an application that generates SQL dynamically, this can result in SQL injection attacks. For example, if you generate SQL code based on a user's selections in a user interface and do not take appropriate measures, an attacker could inject malicious SQL code to change the logic of your initial query, thereby reading, changing, or deleting sensitive data.

  Parameterized queries help protect against SQL injections attacks by handling input arguments separately from the rest of your SQL code and interpreting these arguments as literal values. Parameters also help with code reusability.
- By default, any returned data is in JSON array format, and the default location for any of the SQL statement's data results is within the response payload. To make this behavior explicit, add `"format":"JSON_ARRAY","disposition":"INLINE"` to the request payload. If you attempt to return data results larger than 25 MiB in the response payload, a failure status is returned and the SQL statement is canceled. For data results larger than 25 MiB, you can use external links instead of trying to return it in the response payload, which is demonstrated in Step 3.
- The command stores the response payload's contents to a local file. Local data storage is not supported by the Databricks SQL Statement Execution API directly.
- By default, after 10 seconds, if the SQL statement has not yet finished executing through the warehouse, the Databricks SQL Statement Execution API returns only the SQL statement ID and its current status, instead of the statement's result. To change this behavior, add `"wait_timeout"` to the request and set it to `"<x>s"`, where `<x>` can be between `5` and `50` seconds inclusive, for example `"50s"`. To return the SQL statement ID and its current status immediately, set `wait_timeout` to `0s`.
- By default, the SQL statement continues to run if the timeout period is reached. To cancel a SQL statement if the timeout period is reached instead, add `"on_wait_timeout":"CANCEL"` to the request payload.
- To limit the number of bytes returned, add `"byte_limit"` to the request and set it to the number of bytes, for example `1000`.
- To limit the number of rows returned, instead of adding a `LIMIT` clause to `statement`, you can add `"row_limit"` to the request and set it to the number of rows, for example `"statement":"SELECT * FROM lineitem","row_limit":2`.
- If the result is larger than the specified `byte_limit` or `row_limit`, the `truncated` field is set to `true` in the response payload.
- To tag a statement for cost attribution and filtering, add a `query_tags` array to the request, for example `"query_tags": [{"key": "team", "value": "finance"}]`. Tags appear in `system.query.history`. See [Query tags](<../../09_Data_warehousing/query_tags/_index.md>).

If the statement's result is available before the wait timeout ends, the response is as follows:

```json
{
  "manifest": {
    "chunks": [
      {
        "chunk_index": 0,
        "row_count": 2,
        "row_offset": 0
      }
    ],
    "format": "JSON_ARRAY",
    "schema": {
      "column_count": 3,
      "columns": [
        {
          "name": "l_orderkey",
          "position": 0,
          "type_name": "LONG",
          "type_text": "BIGINT"
        },
        {
          "name": "l_extendedprice",
          "position": 1,
          "type_name": "DECIMAL",
          "type_precision": 18,
          "type_scale": 2,
          "type_text": "DECIMAL(18,2)"
        },
        {
          "name": "l_shipdate",
          "position": 2,
          "type_name": "DATE",
          "type_text": "DATE"
        }
      ]
    },
    "total_chunk_count": 1,
    "total_row_count": 2,
    "truncated": false
  },
  "result": {
    "chunk_index": 0,
    "data_array": [
      ["2", "71433.16", "1997-01-28"],
      ["7", "86152.02", "1996-01-15"]
    ],
    "row_count": 2,
    "row_offset": 0
  },
  "statement_id": "00000000-0000-0000-0000-000000000000",
  "status": {
    "state": "SUCCEEDED"
  }
}
```

If the wait timeout ends before the statement's result is available, the response looks like this instead:

```json
{
  "statement_id": "00000000-0000-0000-0000-000000000000",
  "status": {
    "state": "PENDING"
  }
}
```

If the statement's result data is too large (for example in this case, by running `SELECT l_orderkey, l_extendedprice, l_shipdate FROM lineitem LIMIT 300000`), the result data is chunked and looks like this instead. Note that `"...": "..."` indicates omitted results here for brevity:

```json
{
  "manifest": {
    "chunks": [
      {
        "chunk_index": 0,
        "row_count": 188416,
        "row_offset": 0
      },
      {
        "chunk_index": 1,
        "row_count": 111584,
        "row_offset": 188416
      }
    ],
    "format": "JSON_ARRAY",
    "schema": {
      "column_count": 3,
      "columns": [
        {
          "...": "..."
        }
      ]
    },
    "total_chunk_count": 2,
    "total_row_count": 300000,
    "truncated": false
  },
  "result": {
    "chunk_index": 0,
    "data_array": [["2", "71433.16", "1997-01-28"], ["..."]],
    "next_chunk_index": 1,
    "next_chunk_internal_link": "/api/2.0/sql/statements/00000000-0000-0000-0000-000000000000/result/chunks/1?row_offset=188416",
    "row_count": 188416,
    "row_offset": 0
  },
  "statement_id": "00000000-0000-0000-0000-000000000000",
  "status": {
    "state": "SUCCEEDED"
  }
}
```
