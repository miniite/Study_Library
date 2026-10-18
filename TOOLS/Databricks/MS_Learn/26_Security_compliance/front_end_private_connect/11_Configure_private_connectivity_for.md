---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/11_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Register your private endpoint

[← Configure private connectivity for an existing workspace - Create `general_access` private endpoint](<10_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Allowlist your private endpoint to workspaces with context-based ingress →](<12_Configure_private_connectivity_for.md>) · section 11/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create your private endpoint in the Azure portal, register it with Azure Databricks.

1. Go to the Azure Databricks account console.
2. In the sidebar, click **Security** > **Networking** > **Endpoints** > **Register endpoint**.
