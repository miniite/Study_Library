---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secure_cluster_connectivity/02_Enable_secure_cluster_connectivity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable secure cluster connectivity - Enable secure cluster connectivity on a new workspace

[← Secure cluster connectivity overview](<01_Secure_cluster_connectivity_overvi.md>) · [Add secure cluster connectivity to an existing workspace →](<03_Add_secure_cluster_connectivity_to.md>) · section 2/4 of [Enable secure cluster connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about secure cluster connectivity, which provides customer VPCs with no open ports and Databricks Runtime cluster nodes with no public IP addresses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Secure cluster connectivity is automatically enabled when you create a workspace using the Azure portal or an Azure Resource Manager (ARM) template.

- Azure Portal: When you provision the workspace, on the **Networking** tab, **Deploy Azure Databricks workspace with Secure Cluster Connectivity (No Public IP)** is defaulted to **Yes**.

  For detailed instructions on using the Azure portal to create a workspace, see [Use the portal to create an Azure Databricks workspace](<../../03_Sign_up_for_Databricks/free_trial.md#portal>).
- ARM template: The `enableNoPublicIp` parameter within the `Microsoft.Databricks/workspaces` resource is set to `true` by default in version 2024-05-01 and above. If the `enableNoPublicIp` parameter is not explicitly included in the template, it will behave as if it were set to true. You can explicitly override this default by setting `enableNoPublicIp` to false in your template.

  For detailed instructions on using an ARM template to create a workspace, see [Deploy a workspace with an ARM template](<../../25_Administration/arm_template.md>).
  For ARM templates that use VNet Injection, see [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../vnet_inject/_index.md>).
