---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_one"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie One

**Learn page, split into 3 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-one/)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie One is the simplified Azure Databricks UI for business users to view AI/BI dashboards, ask questions in natural language, and run Azure Databricks Apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/](https://learn.microsoft.com/en-us/azure/databricks/genie-one/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie One is the simplified Azure Databricks UI for business users, a single entry point for interacting with data and AI without navigating technical concepts like compute, queries, models, or notebooks.

Note

Genie One was previously known as Databricks One.

Genie One enables users to:

- View and interact with AI/BI dashboards to track key performance indicators (KPIs) and analyze metrics.
- Ask data questions in natural language.
- Use custom-built Databricks Apps that combine analytics, AI, and workflows.

When enabled, the home page also shows personalized starter questions: one-click prompts tailored to your recent activity that open a chat. See [Personalized starter questions](<../chat/_index.md>) (Beta).

Genie One is available at two levels:

- **Workspace-level**: Scoped to a single workspace and available only to its members; account-only users don't have access. Workspace members need at least one workspace entitlement. **Consumer access**, the least-privileged option, is enough for Genie One chat. Higher entitlements such as **Databricks SQL access**, **Workspace access**, and workspace admin also qualify. See [What is consumer access?](<../consumers.md>) and [Manage entitlements](<../../26_Security_compliance/entitlements.md>).
- **Account-level**: A unified view across all workspaces in your Azure Databricks account. Available to all account users. Users can only access assets explicitly shared with them. To view data from a specific workspace, the Consumer access entitlement is required for that workspace.

Users in a registered identity provider who aren't assigned to a workspace can use a [limited account-only experience](<../account_only_user_access.md>). This feature is in Beta.

## Sections (read in order)

1. [Open Genie One](<01_Open_Genie_One.md>)
2. [Interact with data assets](<02_Interact_with_data_assets.md>)
3. [Account-level Genie One data handling and processing](<03_Account_level_Genie_One_data_handl.md>)
