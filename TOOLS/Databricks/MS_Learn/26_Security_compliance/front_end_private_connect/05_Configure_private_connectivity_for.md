---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/05_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Verify VNet-injected workspace with public access enabled

[← Configure private connectivity for an existing workspace](<04_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Create `databricks_ui_api` private endpoint →](<06_Configure_private_connectivity_for.md>) · section 5/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Go to your Azure Databricks workspace in the Azure portal.
2. In the workspace overview section, verify your Azure Databricks workspace uses your own virtual network:
   1. Under **Settings**, select the **Networking** tab. Confirm the following settings:
      1. **Secure cluster connectivity (No Public IP)** is enabled.
      2. **Allow Public Network Access** is **Enabled**.
