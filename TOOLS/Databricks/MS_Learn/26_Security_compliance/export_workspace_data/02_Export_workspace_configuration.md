---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/export_workspace_data/02_Export_workspace_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Export workspace data - Export workspace configuration

[← Overview + Plan your export](<01_Overview_Plan_your_export.md>) · [Export data →](<03_Export_data.md>) · section 2/6 of [Export workspace data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to export workspace configuration, data, and AI assets from Databricks for compliance, backup, and migration needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Terraform exporter is the primary tool for exporting workspace configuration. It generates Terraform configuration files that represent your workspace assets as code.

### Use Terraform exporter

The Terraform exporter is built into the Azure Databricks Terraform provider and generates Terraform configuration files for workspace resources including notebooks, jobs, clusters, users, groups, secrets, and access control lists. The exporter must be run separately for each workspace. See [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>).

**Prerequisites:**

- Terraform installed on your machine
- Azure Databricks authentication configured
- Admin privileges on the workspace you want to export

To export workspace resources:

1. Review the [example usage video](https://registry.terraform.io/providers/databricks/databricks/latest/docs/guides/experimental-exporter#example-usage) for a walkthrough of the exporter.
2. Download and install the Terraform provider with the exporter tool:

   ```bash
   wget -q -O terraform-provider-databricks.zip $(curl -s https://api.github.com/repos/databricks/terraform-provider-databricks/releases/latest|grep browser_download_url|grep linux_amd64|sed -e 's|.*: "\([^"]*\)".*$|\1|')
   unzip -d terraform-provider-databricks terraform-provider-databricks.zip
   ```

   Note

   The download command targets Linux (`linux_amd64`) and uses `wget`. On macOS or Windows, download the matching build (`darwin_arm64`, `darwin_amd64`, or `windows_amd64`) from the [releases page](https://github.com/databricks/terraform-provider-databricks/releases), and use `curl` or PowerShell `Invoke-WebRequest` instead of `wget`. On macOS, if Gatekeeper blocks the binary, clear the quarantine attribute by running `xattr -d com.apple.quarantine <binary>`.
3. Set up authentication environment variables for your workspace:

   ```bash
   export DATABRICKS_HOST=https://your-workspace-url
   export DATABRICKS_TOKEN=your-token
   ```

   To reuse an existing configuration profile instead of setting the host and token, set the `DATABRICKS_CONFIG_PROFILE` environment variable to your profile name.
4. Run the exporter to generate Terraform configuration files:

   ```bash
   terraform-provider-databricks exporter \
     -directory ./exported-workspace \
     -listing notebooks,jobs,compute,users,groups,secrets \
     -skip-interactive
   ```

   Common exporter options:

   - `-listing`: Specify resource types to export (comma-separated)
   - `-services`: Alternative to listing for filtering resources
   - `-directory`: Output directory for generated `.tf` files
   - `-incremental`: Run in incremental mode for staged migrations
5. Review the generated `.tf` files in the output directory. The exporter creates one file for each resource type.

Note

The Terraform exporter focuses on workspace configuration and metadata. It doesn't export the actual data stored in tables or Databricks File System. You must export data separately using the approaches described in the following sections.

### Export specific asset types

For assets not fully covered by the Terraform exporter, use these approaches:

- **Notebooks**: Download notebooks individually from the workspace UI or use the Workspace API to export notebooks programmatically. See [Manage workspace objects](<../../05_Workspace_UI/workspace_objects.md>).
- **Secrets**: Secrets can't be exported directly for security reasons. You must manually recreate secrets in the target environment. Document secret names and scopes for reference.
- **MLflow objects**: Use the mlflow-export-import tool to export experiments, runs, and models. See the [ML assets section](#ml) below.
