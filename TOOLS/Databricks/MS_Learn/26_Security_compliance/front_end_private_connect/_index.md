---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces

**Learn page, split into 15 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides instructions to configure inbound private connectivity between users and their Azure Databricks workspaces.

| Resource | Description |
| --- | --- |
| [Configure classic compute plane private connectivity to Azure Databricks](<../private_link_standard/_index.md>) | To enable classic compute plane private connectivity to Azure Databricks. |
| [Configure private connectivity to Azure resources](<../serverless_private_link/_index.md>) | To connect from the serverless compute plane to Azure resources. |

## Sections (read in order)

1. [Why choose an inbound connection?](<01_Why_choose_an_inbound_connection.md>)
2. [Connectivity model](<02_Connectivity_model.md>)
3. [Prerequisites](<03_Prerequisites.md>)
4. [Configure private connectivity for an existing workspace](<04_Configure_private_connectivity_for.md>)
5. [Configure private connectivity for an existing workspace - Verify VNet-injected workspace with public access enabled](<05_Configure_private_connectivity_for.md>)
6. [Configure private connectivity for an existing workspace - Create `databricks_ui_api` private endpoint](<06_Configure_private_connectivity_for.md>)
7. [Configure private connectivity for an existing workspace - Create a `browser_authentication` workspace](<07_Configure_private_connectivity_for.md>)
8. [Configure private connectivity for an existing workspace - Configure and verify DNS](<08_Configure_private_connectivity_for.md>)
9. [Configure private connectivity for an existing workspace - Verify private network access](<09_Configure_private_connectivity_for.md>)
10. [Configure private connectivity for an existing workspace - Create `general_access` private endpoint](<10_Configure_private_connectivity_for.md>)
11. [Configure private connectivity for an existing workspace - Register your private endpoint](<11_Configure_private_connectivity_for.md>)
12. [Configure private connectivity for an existing workspace - Allowlist your private endpoint to workspaces with context-based ingress](<12_Configure_private_connectivity_for.md>)
13. [Configure private connectivity for an existing workspace - Configure DNS for the general access endpoint](<13_Configure_private_connectivity_for.md>)
14. [Configure inbound Private Link for workspaces with managed disaster recovery](<14_Configure_inbound_Private_Link_for.md>)
15. [Custom DNS configuration](<15_Custom_DNS_configuration.md>)
