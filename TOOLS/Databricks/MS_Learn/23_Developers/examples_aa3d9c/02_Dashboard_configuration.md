---
id: "TOOLS/Databricks/MS_Learn/23_Developers/examples_aa3d9c/02_Dashboard_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration examples - Dashboard configuration

[← Bundle scenarios](<01_Bundle_scenarios.md>) · [Job configuration →](<03_Job_configuration.md>) · section 2/4 of [Bundle configuration examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Find bundle configuration examples for common bundle use cases and features, including jobs and pipelines running on serverless.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains dashboard configuration examples. For dashboard configuration details, see [dashboard](<../resources/24_dashboard.md#dashboard>).

### Dashboard catalog and schema parameterization

You can define a single catalog and schema for the datasets within a dashboard when deploying it with Declarative Automation Bundles using the `dataset_catalog` and `dataset_schema` fields of the [dashboard resource](<../resources/24_dashboard.md#dashboard>).

Note

To parameterize specific table references inside of SQL, you can use the `current_catalog()` function.

The following example bundle configuration defines variables to set the catalog and schema values for the `dev` and `prod` targets. It assumes that there is a file [`nyc_taxi_trip_analysis.lvdash.json`](https://github.com/databricks/bundle-examples/blob/main/knowledge_base/dashboard_nyc_taxi/src/nyc_taxi_trip_analysis.lvdash.json) in the `src` folder of the bundle.

```yaml
bundle:
  name: dashboard-bundle

variables:
  warehouse_id:
    description: Warehouse
    default: baf79a9e4ze90f02
  catalog_name:
    description: 'Catalog name'
    default: test_catalog
  schema_name:
    description: 'Schema name'
    default: ${workspace.current_user.short_name}

resources:
  dashboards:
    nyc_taxi_trip_analysis:
      display_name: 'NYC Taxi Trip Analysis'
      file_path: src/nyc_taxi_trip_analysis.lvdash.json
      warehouse_id: ${var.warehouse_id}
      dataset_catalog: ${var.catalog}
      dataset_schema: ${var.schema}

targets:
  dev:
    mode: development
    default: true
    workspace:
      host: https://myworkspace.cloud.databricks.com
    variables:
      catalog: dev_catalog
      schema: ${workspace.current_user.short_name}

  prod:
    mode: production
    workspace:
      host: https://myworkspace.cloud.databricks.com
      root_path: /Workspace/Users/someone@example.com/.bundle/${bundle.name}/${bundle.target}
    variables:
      catalog_name: prod_catalog
      schema_name: prod_schema
    permissions:
      - user_name: someone@example.com
        level: CAN_MANAGE
```
