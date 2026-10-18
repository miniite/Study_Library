---
id: "TOOLS/Databricks/MS_Learn/25_Administration/readiness_report"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management readiness report

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report)

<!-- explainer:start -->
> **From Microsoft Learn** - Find external ID and group membership divergences between Azure Databricks and your identity provider with the automatic identity management readiness report.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The automatic identity management readiness report helps account admins identify and resolve external ID and group membership divergences between Azure Databricks and your identity provider (IdP). Because automatic identity management only functions within identity-federated workspaces, Databricks recommends enabling identity federation across all workspaces in the account.

For an overview of automatic identity management, see [Automatic identity management](<../automatic_identity_management/_index.md>). To migrate an existing account, see [Migrate to automatic identity management with Microsoft Entra ID](<../migrate_to_aim/_index.md>).

## Sections (read in order)

1. [About divergences + Issues the report detects](<01_About_divergences_Issues_the_repor.md>)
2. [Run the readiness report](<02_Run_the_readiness_report.md>)
3. [Interpret the report output](<03_Interpret_the_report_output.md>)
4. [Error categories and remediation](<04_Error_categories_and_remediation.md>)
