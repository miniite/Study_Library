---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/09_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Verify private network access

[← Configure private connectivity for an existing workspace - Configure and verify DNS](<08_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Create `general_access` private endpoint →](<10_Configure_private_connectivity_for.md>) · section 9/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Confirm that you can access the workspace through your private network connection.

#### From a connected network

If your on-premises network already connects to your Azure VNet by VPN or ExpressRoute, the test is simple:

- From your computer, open a web browser and go directly to your Azure Databricks workspace URL to log in. A successful login confirms that your private connection works.

#### Using a test VM

If you cannot access the workspace VNet from your current location, create a temporary virtual machine (a "jump box") to test from:

1. Create a VM: In the Azure portal, create a Windows virtual machine. Place it in a subnet using the same transit VNet where you configured your inbound private endpoint.
2. Connect to the VM: Use a Remote Desktop client to connect to your new VM.
3. Test from the VM: After you connect to the VM, open a web browser, go to the Azure portal, and find your Azure Databricks workspace.
4. Launch Workspace: Click **Launch Workspace**. A successful login confirms that access from within your private VNet works correctly.

#### Verify DNS with nslookup

1. Connect to a virtual machine inside your configured VNet or to your on-premises network via VPN or Azure ExpressRoute. Your machine must be able to use Azure's private DNS.
2. Open a command prompt or terminal and use `nslookup` to verify DNS resolution.

```bash
# Verify the workspace URL resolves to a private IP
nslookup adb-xxxxxxxxxxxxxxxx.x.azuredatabricks.net

# Expected output:
# Server:  <your-dns-server>
# Address: <your-dns-server-ip>
#
# Name:    adb-xxxxxxxxxxxxxxxx.x.privatelink.azuredatabricks.net
# Address: 10.10.1.4  <-- This should be the private IP of your 'databricks_ui_api' endpoint
# Aliases: adb-xxxxxxxxxxxxxxxx.x.azuredatabricks.net
```
