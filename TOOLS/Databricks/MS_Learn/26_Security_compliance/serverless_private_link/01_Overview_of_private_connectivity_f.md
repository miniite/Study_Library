---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_private_link/01_Overview_of_private_connectivity_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure private connectivity to Azure resources - Overview of private connectivity for serverless compute

[← overview](<_index.md>) · [Set up private endpoints using the account console →](<02_Set_up_private_endpoints_using_the.md>) · section 1/6 of [Configure private connectivity to Azure resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about configuring Azure Private Link for serverless communication to Azure services
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless network connectivity is managed with network connectivity configurations (NCCs). Account admins create NCCs in the account console, and a single NCC can be attached to one or more workspaces.

When you add a private endpoint in an NCC, Azure Databricks creates a private endpoint request to your Azure resource. Once the owner of the resource approves the request, Azure Databricks uses that private endpoint to access resources from the serverless compute plane. The private endpoint is dedicated to your Azure Databricks account and accessible only from authorized workspaces.

NCC private endpoints are supported from SQL warehouses, jobs, notebooks, Lakeflow pipelines, and model serving endpoints.

Note

- NCC private endpoints are supported for data sources that you manage and the workspace storage account. For details on configuring private endpoints for the workspace storage account, see [Enable firewall support for your workspace storage account](<../firewall_support/_index.md>).
- Model serving uses Azure blob storage path to download model artifacts, so create a private endpoint for your sub-resource ID blob. You will need DFS to log models in Unity Catalog from serverless notebooks.
- SecureConnect requires both `blob` and `dfs` private endpoints. Create a private endpoint rule for each sub-resource type on your storage account. For details, see [Share data behind a firewall with SecureConnect](<../../10_Data_sharing/secureconnect_provider/_index.md>).

For more information on NCCs, see [What is a network connectivity configuration (NCC)?](<../serverless_network_security.md#ncc>).

### Azure

## Requirements

- Your account and workspace must be on the Premium plan.
- You must be an Azure Databricks account admin.
- Each Azure Databricks account can have up to 10 NCCs per region.
- Each region can have 100 private endpoints, distributed as needed across 1-10 NCCs.
- Each NCC can be attached to up to 50 workspaces.
