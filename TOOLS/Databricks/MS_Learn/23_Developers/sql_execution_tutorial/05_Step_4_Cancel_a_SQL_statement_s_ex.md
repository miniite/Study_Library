---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sql_execution_tutorial/05_Step_4_Cancel_a_SQL_statement_s_ex"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statement Execution API: Run SQL on warehouses - Step 4: Cancel a SQL statement's execution

[← Step 3: Fetch large results using external links](<04_Step_3_Fetch_large_results_using_e.md>) · [Security best practices →](<06_Security_best_practices.md>) · section 5/6 of [Statement Execution API: Run SQL on warehouses](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use the SQL Statement Execution API in Databricks SQL with this hands-on tutorial.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you need to cancel a SQL statement that has not yet succeeded, run the following command:

### Databricks CLI

```bash
databricks api post /api/2.0/sql/statements/${SQL_STATEMENT_ID}/cancel \
--profile <profile-name> \
--json '{}'
```

Replace `<profile-name>` with the name of your Azure Databricks [configuration profile](<../config_profiles.md>) for authentication.

### curl

```bash
curl --request POST \
https://${DATABRICKS_HOST}/api/2.0/sql/statements/${SQL_STATEMENT_ID}/cancel \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}"
```
