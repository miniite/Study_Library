---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/private_link_standard/03_Option_2_Configure_an_existing_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure classic compute plane private connectivity to Azure Databricks - Option 2: Configure an existing workspace

[← Option 1: Configure for a new workspace](<02_Option_1_Configure_for_a_new_works.md>) · [Shared steps →](<04_Shared_steps.md>) · section 3/4 of [Configure classic compute plane private connectivity to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Configure Azure Private Link for classic compute plane private connectivity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Before you begin, stop all compute resources, such as clusters and SQL warehouses, in the workspace. The update fails if any compute resources are running.

### Update workspace networking settings

1. Go to your Azure Databricks workspace in the Azure portal.
2. Under **Settings**, click **Networking**.
3. Confirm that **Secure cluster connectivity (No Public IP)** is set to **Yes**.
4. Change **Required NSG rules** to **NoAzureDatabricksRules**.
5. Click **Save**. The network update can take over 15 minutes to complete.

### Create a private endpoint on the workspace VNet

1. From your workspace's **Networking** tab, select **Private endpoint connections**.
2. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Private endpoint**.
3. Select the resource group for the endpoint, provide a name such as `my-workspace-fe-pe`, and verify that the region matches your workspace.
4. On the **Resources** tab, set **Target sub-resource** to `databricks_ui_api`.
5. Select the VNet associated with your workspace.
6. Select your private endpoint subnet.
7. Verify that **Integrate with private DNS zone** is set to **Yes**. Azure automatically selects the `privatelink.azuredatabricks.net` zone. If one doesn't already exist, Azure shows a new `privatelink.azuredatabricks.net` zone.
