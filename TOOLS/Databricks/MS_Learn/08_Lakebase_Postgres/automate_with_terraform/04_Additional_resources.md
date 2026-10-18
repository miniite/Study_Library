---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/automate_with_terraform/04_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Terraform for Lakebase - Additional resources

[← Serialize sibling resources with `depends_on`](<03_Serialize_sibling_resources_with_d.md>) · [overview ↑](<_index.md>) · section 4/4 of [Get started with Terraform for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Get started with Terraform to create Lakebase projects, branches, and endpoints, and learn how to delete them when finished.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Typical Lakebase project setup with Terraform](<../terraform_typical_project.md>) — complete production-ready example with HA, service principal, synced table, and Databricks App

- [`databricks_postgres_project` on the Terraform Registry](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_project). Entry point for Lakebase resources. The Registry sidebar links from here to `postgres_branch`, `postgres_endpoint`, `postgres_role`, and `postgres_database`.
- [Azure Databricks Terraform provider](<../../23_Developers/terraform/_index.md>)
- [Manage Lakebase projects](<../manage_projects.md>)
- [Branch-based development tutorial](<../dev_workflow_tutorial.md>)

- [Update your Terraform configuration to use Autoscaling resources](<../update_to_autoscaling_terraform/_index.md>)
