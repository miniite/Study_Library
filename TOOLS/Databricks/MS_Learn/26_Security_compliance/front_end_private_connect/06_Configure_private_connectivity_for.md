---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/06_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Create `databricks_ui_api` private endpoint

[← Configure private connectivity for an existing workspace - Verify VNet-injected workspace with public access enabled](<05_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Create a `browser_authentication` workspace →](<07_Configure_private_connectivity_for.md>) · section 6/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. From your workspace's **Networking** tab, select **Private endpoint connections**.
2. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Private endpoint**.
3. Select the resource group for the endpoint, provide a name like `my-workspace-fe-pe`. Verify the region matches your workspace.
4. Click **Next: Resource**.
5. Set **Target sub-resource** to `databricks_ui_api`.
6. Click **Next: Virtual Network**.
7. Select your transit VNet. Your transit VNet is a separate, pre-existing VNet in your network architecture that manages and secures egress traffic, often containing a central firewall.
8. Select the subnet that hosts the private endpoints.
9. Click **Next** and verify **Integrate with private DNS zone** is set to **Yes**. It should automatically select the `privatelink.azuredatabricks.net` zone.

Note

Link the private DNS zone to your transit VNet and, for better organization, place it in a separate resource group with your other private DNS zones.
