---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_sp/03_Databricks_Connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Microsoft Entra service principals - Databricks Connect

[← Configuration profiles](<02_Configuration_profiles.md>) · [Terraform →](<04_Terraform.md>) · section 3/7 of [Authenticate with Microsoft Entra service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to set up authentication for Azure Databricks by using Microsoft Entra service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Microsoft Entra service principal authentication is supported on the following Databricks Connect versions:

- For Python, Databricks Connect for Databricks Runtime 13.1 and above.
- For Scala, Databricks Connect for Databricks Runtime 13.3 LTS and above.

For Databricks Connect, you can either:

- **Use a config profile:** Set workspace-level values in your `.databrickscfg` file as described on the **Profile** tab. Also set the `cluster_id` to your workspace instance URL.
- **Use environment variables:** Set the same values as shown on the **Environment** tab. Also set the `DATABRICKS_CLUSTER_ID` to your workspace instance URL.

Values in `.databrickscfg` take precedence over environment variables.

To initialize Databricks Connect with these settings, see [Compute configuration for Databricks Connect](<../cluster_config/_index.md>).

## Visual Studio Code extension

For the Databricks IDE extension, do the following:

1. Set the values in your `.databrickscfg` file for Azure Databricks [workspace-level operations](https://docs.databricks.com/api/workspace) as specified on the **Profile** tab.
2. In the **Configuration** pane of the Databricks IDE extension, click **Configure Databricks**.
3. In the **Command Palette**, for **Databricks Host**, enter your [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`, and then press `Enter`.
4. In the **Command Palette**, select your target profile's name in the list for your URL.

For more details, see [Set up authorization for the Databricks IDE extension](<../authentication.md>).
