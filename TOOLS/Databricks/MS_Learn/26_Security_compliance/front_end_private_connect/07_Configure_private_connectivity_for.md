---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/07_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Create a `browser_authentication` workspace

[← Configure private connectivity for an existing workspace - Create `databricks_ui_api` private endpoint](<06_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Configure and verify DNS →](<08_Configure_private_connectivity_for.md>) · section 7/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a private endpoint for browser authentication to support SSO over your private network path. Azure Databricks recommends hosting this endpoint on a dedicated private web auth workspace.

#### Create a resource group

1. In the Azure portal, navigate to and select **Resource groups**.
2. Click **+ Create**.
3. Provide a **Name** for the resource group, such as `web-auth-rg-eastus`.
4. For **Region**, select the same Azure region where your production Databricks workspaces are deployed.
5. Click **Review + create**, then **Create**.

#### Create a VNet

1. In the Azure portal, search for and select **Virtual networks**.
2. Click **+ Create**.
3. On the **Basics** tab, select the **Resource group** you just created and give the VNet a descriptive **Name**, like `web-auth-vnet-eastus`.
4. Verify the **Region** matches your resource group.
5. On the **IP Addresses** tab, define an IP address space for the VNet, for example, `10.20.0.0/16`. You are also prompted to create an initial subnet.
6. Select **Review + create**, then **Create**.

#### Create and secure the private web auth workspace

1. In the Azure portal, search for and select **Azure Databricks**. Click **+ Create**.
2. On the **Basics** tab, configure the following:
   1. Select the **Resource group** you just created.
   2. Give the workspace a descriptive name, like `WEB_AUTH_DO_NOT_DELETE_<region>`.
   3. Select the same region as your resource group and VNet.
3. Click **Next:Networking** and configure the following:
   1. **Deploy Azure Databricks workspace with Secure Cluster Connectivity (No Public IP)**: Select **Yes**.
   2. **Deploy Azure Databricks workspace in your own Virtual Network (VNet)**: Select **Yes**.
   3. **Virtual Network**: Select the VNet you just created. You are prompted to define subnet ranges.
   4. **Public Network Access**: Select **Disabled**.
   5. **Required NSG Rules**: Select **NoAzureDatabricksRules**.
4. Click **Review + create**, then **Create**.

After you create the workspace, protect it from accidental deletion.

1. In the Azure portal, navigate to the workspace you just created.
2. Go to **Settings** and select **Locks**.
3. Click **+ Add**.
4. Set the **Lock type** to **Delete** and provide a descriptive **Lock name**.
5. Click **OK**.

Note

- Do not run any Databricks workloads, such as clusters, jobs, in this workspace.
- Do not add any private endpoints other than `browser_authentication`. Specifically, do not create a `databricks_ui_api` endpoint for this workspace.

#### Create the browser\_authentication private endpoint

After creating the workspace, you must create the `browser_authentication` private endpoint to connect it to your transit VNet.

1. From the web auth workspace's **Networking** tab, select **Private endpoint connections**.
2. Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Private endpoint**.
3. Select the resource group for the endpoint, provide a name like `web-auth-browser-auth-pe`. Verify the region matches your workspace.
4. Click **Next: Resource**.
5. Set **Target sub-resource** to `browser_authentication`.
6. Click **Next: Virtual Network**.
7. Select your transit VNet (the same VNet used for the [`databricks_ui_api` private endpoint](#private-endpoints)).
8. Select the subnet that hosts the private endpoints.
9. Click **Next** and verify **Integrate with private DNS zone** is set to **Yes**. It should automatically select the `privatelink.azuredatabricks.net` zone.
10. Complete the endpoint creation.
