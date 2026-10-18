---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/automate_with_terraform/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Terraform for Lakebase - Prerequisites

[← overview](<_index.md>) · [Quickstart: Manage a Lakebase project with Terraform →](<02_Quickstart_Manage_a_Lakebase_proje.md>) · section 1/4 of [Get started with Terraform for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Get started with Terraform to create Lakebase projects, branches, and endpoints, and learn how to delete them when finished.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you need:

- Terraform installed (version 1.0 or higher). See [Install Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli).
- A service principal configured for OAuth machine-to-machine (M2M) authentication with CAN MANAGE permission on the Lakebase project. This guide requires CAN MANAGE (CAN USE is insufficient because it does not allow creating or updating resources). See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>) and [Manage project permissions](<../manage_project_permissions/_index.md>).

## Lakebase Terraform semantics

Lakebase resources use Terraform semantics with spec/status fields for declarative state management. The `spec` field defines your desired state, while the `status` field shows the current state.

Important

**Important: Drift detection and changes outside of Terraform**

Changes made to Lakebase resources outside of Terraform (using the UI, CLI, or API) are not detected by Terraform's standard drift detection.

For complete details on how spec/status fields work, drift detection behavior, and state management requirements, see the [databricks\_postgres\_project](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_project) resource documentation.

## Resource hierarchy

Lakebase resources follow a parent-child hierarchy: you create parent resources before children, and delete children before parents. For the full resource model (projects, branches, computes, databases, and more), see [Projects](<../projects_f51e42.md>).

**Order of operations for this guide:** Project → Branch → Endpoint
