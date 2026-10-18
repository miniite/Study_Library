---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_private_link/04_Next_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure private connectivity to Azure resources - Next steps

[← Configure Private Link to Azure App Gateway v2](<03_Configure_Private_Link_to_Azure_Ap.md>) · [Set up private endpoints using the account console (Azure China) →](<05_Set_up_private_endpoints_using_the.md>) · section 4/6 of [Configure private connectivity to Azure resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about configuring Azure Private Link for serverless communication to Azure services
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Resource | Description |
| --- | --- |
| [Manage private endpoint rules](<../manage_private_endpoint_rules.md>) | Update, review, and remove private endpoint rules. |
| [Configure a firewall for serverless compute access](<../serverless_firewall_config/_index.md>) | Set up network firewall rules to control access to Azure services using subnets instead of private endpoints. |
| [What is serverless egress control?](<../network_policies.md>) | Implement additional network security controls and policies to govern serverless compute connectivity. |
| [Serverless compute plane networking](<../serverless_network_security.md>) | Learn about network security options for serverless compute. |

### Azure China

## Azure China requirements

- Your account and workspace must be on the Premium plan.
- You must be an Azure Databricks account admin.
- Each Azure Databricks account can have up to 10 NCCs per region.
- Each account can have up to 20 private endpoints in Azure China.
- Each NCC can be attached to up to 50 workspaces.

Note

In Azure China, NCCs are only supported in the China North 3 region. Because an NCC can only be attached to a workspace in the same region, your workspace must also be in China North 3.
