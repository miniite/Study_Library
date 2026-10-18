---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/08_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Configure and verify DNS

[← Configure private connectivity for an existing workspace - Create a `browser_authentication` workspace](<07_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Verify private network access →](<09_Configure_private_connectivity_for.md>) · section 8/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you deploy the private endpoints, you must verify that DNS correctly resolves Azure Databricks URLs to their new private IP addresses.

1. Verify private DNS zone records:
   1. In the Azure portal, search for and navigate to the **Private DNS zone** named `privatelink.azuredatabricks.net`.
   2. Verify the following `A` records exist and point to the private IP addresses of your endpoints:
      1. Workspace UI/API record:
         - **Name**: Your unique workspace ID, like `adb-xxxxxxxxxxxxxxxx.x`
         - **Value**: The private IP address of your `databricks_ui_api` private endpoint.
      2. Browser authentication record:
         - **Name**: Choose a descriptive name like `pl-auth.<your_region>`.
         - **Value**: The private IP address of your `browser_authentication` private endpoint.
