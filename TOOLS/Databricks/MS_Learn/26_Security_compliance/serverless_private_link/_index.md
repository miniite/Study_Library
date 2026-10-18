---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_private_link"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure private connectivity to Azure resources

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about configuring Azure Private Link for serverless communication to Azure services
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to configure private connectivity from serverless compute using the Azure Databricks account console UI. You can also use the [Network connectivity configurations API](https://docs.databricks.com/api/account/networkconnectivity).

If you configure your Azure resource to only accept connections from private endpoints, any connection to the resource from your classic Databricks compute resources also must use private endpoints.

To configure an Azure Storage firewall for serverless compute access using subnets, see [Configure a firewall for serverless compute access](<../serverless_firewall_config/_index.md>). To manage existing private endpoint rules, see [Manage private endpoint rules](<../manage_private_endpoint_rules.md>).

Note

Azure Databricks charges for networking costs when serverless workloads connect to customer resources, and when performance-intensive services egress data cross-region back to clients. See [Understand Databricks networking costs](<../cost_management.md>).

## Sections (read in order)

1. [Overview of private connectivity for serverless compute](<01_Overview_of_private_connectivity_f.md>)
2. [Set up private endpoints using the account console](<02_Set_up_private_endpoints_using_the.md>)
3. [Configure Private Link to Azure App Gateway v2](<03_Configure_Private_Link_to_Azure_Ap.md>)
4. [Next steps](<04_Next_steps.md>)
5. [Set up private endpoints using the account console (Azure China)](<05_Set_up_private_endpoints_using_the.md>)
6. [Configure Private Link to Azure App Gateway v2 (Azure China)](<06_Configure_Private_Link_to_Azure_Ap.md>)
