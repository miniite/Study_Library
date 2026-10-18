---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/automate_with_terraform"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Terraform for Lakebase

**Learn page, split into 4 sections** · `get-started` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started with Terraform to create Lakebase projects, branches, and endpoints, and learn how to delete them when finished.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Terraform support for Lakebase is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This guide helps you get started with Terraform to manage Lakebase resources using the Azure Databricks Terraform provider. You'll create a project, add a development branch and endpoint, and then delete them when finished. This is a typical workflow for managing development and testing environments.

Tip

This guide covers a subset of available Terraform commands. For the complete resource reference and all available configuration options, see the [Azure Databricks provider documentation on the Terraform Registry](https://registry.terraform.io/providers/databricks/databricks/latest/docs).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Quickstart: Manage a Lakebase project with Terraform](<02_Quickstart_Manage_a_Lakebase_proje.md>)
3. [Serialize sibling resources with `depends_on`](<03_Serialize_sibling_resources_with_d.md>)
4. [Additional resources](<04_Additional_resources.md>)
