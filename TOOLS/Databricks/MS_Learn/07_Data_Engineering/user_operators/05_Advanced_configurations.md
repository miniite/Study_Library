---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/05_Advanced_configurations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Advanced configurations

[← Register and deploy your operator to Lakeflow Designer](<04_Register_and_deploy_your_operator.md>) · [Create a complete python-run-function user-defined operator →](<06_Create_a_complete_python_run_funct.md>) · section 5/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Preview mode

Lakeflow Designer supports previews while in design mode. For operators that call external APIs or write to external systems, add an `is_preview` config property so you can skip side effects during preview. When preview mode is enabled, users need to explicitly click **Run** to execute the operator with side effects.

```yaml
config:
  type: object
  properties:
    is_preview:
      type: boolean
      format: is_preview
      default: false
```

Lakeflow Designer automatically sets this value to `true` during preview. Check it in your logic to skip side effects:

```python
# In a python-run-function
if config.get("is_preview"):
    return {"out": inputs["in"]}
```

```sql
-- In a UC function (SQL)
CASE WHEN is_preview THEN 'preview' ELSE /* actual work */ END
```

### Unity Catalog connections

For UC-based SQL operators that call external APIs, use Unity Catalog HTTP connections to securely store credentials:

```sql
CREATE CONNECTION my_api_connection TYPE HTTP OPTIONS (
  host 'https://api.example.com',
  port '443',
  base_path '/v1/',
  bearer_token 'your-token-here'
);
```

Then use the connection in your SQL UDF with the `http_request()` function. For details, see [Connect to external HTTP services](<../../06_Data_guides/http/_index.md>).

### WorkspaceClient

For `python-run-function` operators, you can use the Azure Databricks `WorkspaceClient` to access workspace resources and external APIs:

```python
def run(config, inputs, spark):
    from databricks.sdk import WorkspaceClient
    w = WorkspaceClient()
    # Use w to access workspace resources
```
