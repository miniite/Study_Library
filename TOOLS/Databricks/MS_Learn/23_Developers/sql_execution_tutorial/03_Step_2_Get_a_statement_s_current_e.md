---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sql_execution_tutorial/03_Step_2_Get_a_statement_s_current_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statement Execution API: Run SQL on warehouses - Step 2: Get a statement's current execution status and data result as JSON

[← Step 1: Execute a SQL statement and save the data result as JSON](<02_Step_1_Execute_a_SQL_statement_and.md>) · [Step 3: Fetch large results using external links →](<04_Step_3_Fetch_large_results_using_e.md>) · section 3/6 of [Statement Execution API: Run SQL on warehouses](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use the SQL Statement Execution API in Databricks SQL with this hands-on tutorial.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use a SQL statement's ID to get that statement's current execution status and, if the execution succeeded, that statement's result. If you forget the statement's ID, you can get it from the [query history](<../../09_Data_warehousing/query_history.md>) section of the Databricks SQL console, or by calling the [Query History API](https://docs.databricks.com/api/workspace/queryhistory). For example, you could keep polling this command, checking each time to see if the execution has succeeded.

To get a SQL statement's current execution status and, if the execution succeeded, that statement's result and an API URL fragment for getting any next chunk of JSON data, run the following command. This command assumes that you have an environment variable on your local development machine named `SQL_STATEMENT_ID`, which is set to the value of the ID of the SQL statement from the previous step. Of course, you can substitute `${SQL_STATEMENT_ID}` in the following command with the hard-coded ID of the SQL statement.

### Databricks CLI

```bash
databricks api get /api/2.0/sql/statements/${SQL_STATEMENT_ID} \
--profile <profile-name> \
> 'sql-execution-response.json' \
&& jq . 'sql-execution-response.json' \
&& export NEXT_CHUNK_INTERNAL_LINK=$(jq -r .result.next_chunk_internal_link 'sql-execution-response.json') \
&& echo NEXT_CHUNK_INTERNAL_LINK=$NEXT_CHUNK_INTERNAL_LINK
```

Replace `<profile-name>` with the name of your Azure Databricks [configuration profile](<../config_profiles.md>) for authentication.

### curl

```bash
curl --request GET \
https://${DATABRICKS_HOST}/api/2.0/sql/statements/${SQL_STATEMENT_ID} \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}" \
--output 'sql-execution-response.json' \
&& jq . 'sql-execution-response.json' \
&& export NEXT_CHUNK_INTERNAL_LINK=$(jq -r .result.next_chunk_internal_link 'sql-execution-response.json') \
&& echo NEXT_CHUNK_INTERNAL_LINK=$NEXT_CHUNK_INTERNAL_LINK
```

If the `NEXT_CHUNK_INTERNAL_LINK` is set to a non-`null` value, you can use it to get the next chunk of data, and so on, for example with the following command:

### Databricks CLI

```bash
databricks api get /${NEXT_CHUNK_INTERNAL_LINK} \
--profile <profile-name> \
> 'sql-execution-response.json' \
&& jq . 'sql-execution-response.json' \
&& export NEXT_CHUNK_INTERNAL_LINK=$(jq -r .next_chunk_internal_link 'sql-execution-response.json') \
&& echo NEXT_CHUNK_INTERNAL_LINK=$NEXT_CHUNK_INTERNAL_LINK
```

Replace `<profile-name>` with the name of your Azure Databricks [configuration profile](<../config_profiles.md>) for authentication.

### curl

```bash
curl --request GET \
https://${DATABRICKS_HOST}${NEXT_CHUNK_INTERNAL_LINK} \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}" \
--output 'sql-execution-response.json' \
&& jq . 'sql-execution-response.json' \
&& export NEXT_CHUNK_INTERNAL_LINK=$(jq -r .next_chunk_internal_link 'sql-execution-response.json') \
&& echo NEXT_CHUNK_INTERNAL_LINK=$NEXT_CHUNK_INTERNAL_LINK
```

You can keep running the preceding command, over and over again, to get the next chunk, and so on. Note that as soon as the last chunk is fetched, the SQL statement is closed. After this closure, you cannot use that statement's ID to get its current status or to fetch any more chunks.
