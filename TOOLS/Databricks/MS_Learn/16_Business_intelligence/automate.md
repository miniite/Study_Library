---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/automate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard developer workflows

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to automate dashboard workflows, transfer dashboards across workspaces, and manage dashboard versions with Git.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI/BI dashboards support programmatic and DevOps-oriented workflows for managing dashboards at scale. You can manage dashboards as code using Declarative Automation Bundles and REST APIs, transfer dashboards across workspaces using import and export, and apply source control using Databricks Git folders.

| Capability | Description |
| --- | --- |
| [Programmatic management](#bundles) | Manage dashboards as code using Declarative Automation Bundles or Terraform. Automate creation, updates, and sharing using REST APIs. Schedule routine dashboard refreshes with Lakeflow Jobs. |
| [Import and export](<import_export.md>) | Export dashboards as portable `.lvdash.json` files and import them into other workspaces. Edit serialized dashboard files directly to make bulk updates without using the UI. |
| [Source control](<git_support.md>) | Version-control dashboard files using Databricks Git folders. Implement CI/CD workflows to develop dashboards in branches and deploy them across environments. |

## Manage dashboards with Declarative Automation Bundles

To learn how to manage an AI/BI dashboard using Declarative Automation Bundles, see [dashboard](<../23_Developers/resources/_index.md>). For an example bundle that defines a dashboard, see the [bundle-examples GitHub repository](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/dashboard_nyc_taxi).

Azure Databricks also offers a Terraform provider. See the [Databricks Terraform documentation](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/dashboard).

## Manage dashboards with REST APIs

See [Use Azure Databricks APIs to manage dashboards](<tutorials.md#apis>) for tutorials that demonstrate how to use Azure Databricks REST APIs to manage dashboards. The included tutorials explain how to create, manage, and share them.

## Schedule updates using Lakeflow Jobs

You can configure a task to routinely update an existing published dashboard. To learn more about orchestrating workflows with Lakeflow Jobs, see [Lakeflow Jobs](<../07_Data_Engineering/jobs.md>). To learn how to configure a dashboard task, see [Dashboard task for jobs](<../07_Data_Engineering/dashboard.md>).

Note

Schedule and subscriber lists that you create using the dashboard UI or API are distinct from scheduling and automation associated with a job. See [Automate jobs with schedules and triggers](<../07_Data_Engineering/triggers.md>).
