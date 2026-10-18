---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/02_Required_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - Required permissions

[← Technical requirements and limits](<01_Technical_requirements_and_limits.md>) · [Create a Genie Agent →](<03_Create_a_Genie_Agent.md>) · section 2/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create or edit a Genie Agent, you must have the following permissions and entitlements:

- **Entitlements:** You must have the Databricks SQL workspace entitlement. See [Manage entitlements](<../../26_Security_compliance/entitlements.md>).
- **Compute:** CAN USE access on at least one pro or serverless SQL warehouse.
- **Data access:** `SELECT` privileges on the data used in the agent.
- **Genie Agent ACLs:** At least CAN EDIT permissions on the Genie Agent. Genie Agent creators automatically have CAN MANAGE permissions on agents they create. See [Genie Agent ACLs](<../../26_Security_compliance/access_control/05_Feature_tables_ACLs.md#genie-agent-acls>).

Note

Configuring data and compute access requires elevated permissions, generally restricted to an administrator. See [Create a SQL warehouse](<../../18_Compute/create/_index.md>) and [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

## Manage Genie access

Genie uses partner-powered AI features, which must be enabled at the account and workspace levels. To learn how to manage these features for your account, see [Partner-powered AI features](<../partner_powered.md>).

Note

You must be an account administrator to manage access to this feature. If you disable [Partner-powered AI features](<../partner_powered.md>), users with the Databricks SQL entitlement can still click the **Genie Agents** icon in the sidebar, but they cannot access any Genie Agents.
