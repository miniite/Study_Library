---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/export_workspace_data/05_Validate_exported_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Export workspace data - Validate exported data

[← Export AI and ML assets](<04_Export_AI_and_ML_assets.md>) · [Example scripts and automation →](<06_Example_scripts_and_automation.md>) · section 5/6 of [Export workspace data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to export workspace configuration, data, and AI assets from Databricks for compliance, backup, and migration needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After exporting workspace data, validate that jobs, users, notebooks, and other resources were exported correctly before decommissioning the old environment. Use the checklist you created during the scoping and planning phase to verify that everything you expected to export was successfully exported.

### Verification checklist

Use this checklist to verify your export:

- **Configuration files generated**: Terraform configuration files are created for all required workspace resources.
- **Notebooks exported**: All notebooks are exported with their content and metadata intact.
- **Tables cloned**: Managed tables are successfully cloned to the export location.
- **Data files copied**: Cloud storage data is copied completely without errors.
- **MLflow objects exported**: Experiments, runs, and models are exported with their artifacts.
- **Permissions documented**: Access control lists and permissions are captured in the Terraform configuration.
- **Dependencies identified**: Relationships between assets (for example, jobs referencing notebooks) are preserved in the export.

### Post-export best practices

Validation and acceptance testing is largely driven by your requirements and may vary widely. However, these general best practices apply:

- **Define a testbed**: Create a testbed of jobs or notebooks that validate that secrets, data, mounts, connectors, and other dependencies are working correctly in the exported environment.
- **Start with dev environments**: If moving in a staged fashion, begin with the dev environment and work up to production. This surfaces major issues early and avoids production impacts.
- **Leverage Git folders**: When possible, use Git folders since they live in an external Git repository. This avoids manual export and ensures code is identical across environments.
- **Document the export process**: Record the tools used, commands executed, and any issues encountered.
- **Secure exported data**: Ensure exported data is stored securely with appropriate access controls, especially if it contains sensitive or personally identifiable information.
- **Maintain compliance**: If exporting for compliance purposes, verify that the export meets regulatory requirements and retention policies.
