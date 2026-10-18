---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/become_provider/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/become-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Become a Databricks Marketplace provider - Requirements

[← overview](<_index.md>) · [Sign up to be a Databricks Marketplace provider →](<02_Sign_up_to_be_a_Databricks_Marketp.md>) · section 1/4 of [Become a Databricks Marketplace provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to sign up as a Databricks Marketplace provider, assign admin roles, and create your provider profile.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/become-provider](https://learn.microsoft.com/en-us/azure/databricks/marketplace/become-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To list products in the Databricks Marketplace, you must agree to provider policies, and your account and workspaces must meet certain requirements.

### Policies

To list data products on the Marketplace exchange, you must agree to the [Marketplace provider policies](<../provider_policies.md>).

### Account and workspace requirements

Databricks Marketplace uses [OpenSharing](<../opensharing/_index.md>) to manage secure sharing of data products. OpenSharing, in turn, requires that your Databricks workspace is enabled for Unity Catalog. Your Azure Databricks account and workspaces must therefore meet the following requirements:

- Azure Databricks account on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- An Azure Databricks workspace enabled for Unity Catalog. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>). You do not need to enable all of your workspaces for Unity Catalog. You can create one to manage Marketplace listings.

If you have workspaces that meet these criteria, your users will be able to view the Marketplace home page. Additional permissions are required to create and manage listings. These are enumerated in the sections that follow. If you don't want your users to be able to view the Marketplace home page at all, contact your Azure Databricks account team.

### Permission requirements

To sign up as a private-exchange-only provider, you must be an Azure Databricks account admin. See [Sign up to be a Databricks Marketplace provider](#apply).
