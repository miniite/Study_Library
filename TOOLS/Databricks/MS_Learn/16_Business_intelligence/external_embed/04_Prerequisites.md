---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/04_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - Prerequisites

[← Setup overview](<03_Setup_overview.md>) · [Step 1: Create a service principal →](<05_Step_1_Create_a_service_principal.md>) · section 4/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To implement external embedding, ensure you meet the following prerequisites:

- You must have at least CAN MANAGE permissions on a published dashboard. See [Tutorial: Use sample dashboards](<../../09_Data_warehousing/sample_dashboards.md>) to quickly create and publish an example dashboard, if necessary.
- You must have Databricks CLI version 0.205 or above installed. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) for instructions. To configure and use OAuth authentication, see [OAuth user-to-machine (U2M) authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#oauth-user-to-machine-u2m-authentication).
- A workspace admin must define a list of approved domains that can host the embedded dashboard. See [Manage dashboard and Genie Agent embedding](<../embed.md>) for instructions.
- An external application to host your embedded dashboard. You can use your own application or use the provided sample applications.
