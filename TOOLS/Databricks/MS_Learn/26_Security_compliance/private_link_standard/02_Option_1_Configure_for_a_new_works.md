---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/private_link_standard/02_Option_1_Configure_for_a_new_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure classic compute plane private connectivity to Azure Databricks - Option 1: Configure for a new workspace

[← Why choose a classic compute plane Private Link connection only? + Architecture overview](<01_Why_choose_a_classic_compute_plane.md>) · [Option 2: Configure an existing workspace →](<03_Option_2_Configure_an_existing_wor.md>) · section 2/4 of [Configure classic compute plane private connectivity to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Configure Azure Private Link for classic compute plane private connectivity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to deploy a new Azure Databricks workspace with a classic compute plane Private Link connection.

### Create a resource group

1. In the Azure portal, select **Resource groups** and click **Create**.
2. Name the resource group. Verify the **Region** matches the region where your VNet is deployed.

### Create a VNet

Create a customer-managed VNet, or workspace VNet, in your own Azure subscription. When you choose VNet injection, Azure Databricks deploys its compute resources directly inside this private, secure network that you own. You need this VNet in Step 3.

1. Go to **Virtual networks** and click **Create**.
2. Assign it to the resource group you just created and provide a descriptive name.
3. Select the region where you want to host your Azure Databricks workspace.
4. Define the IP address space for the VNet, such as `10.10.0.0/16`. You are prompted to create an initial subnet with its own range, such as `10.10.1.0/24`.
5. Select **Review + Create** then **Create**.

### Create a new workspace

1. In the Azure portal, search for and select **Azure Databricks**. Click **Create**.
2. Choose the resource group you just created. Verify the **Region** matches the resource group and VNet.
3. Azure Databricks recommends adding "managed" as a prefix in the **Managed resource group** name.
4. On the **Networking** tab, configure the following:
   1. **Deploy Azure Databricks workspace with Secure Cluster Connectivity (No Public IP)**: Select **Yes**.
   2. **Deploy Azure Databricks workspace in your own Virtual Network (VNet)**: Select **Yes**.
   3. Select the workspace VNet you created previously.
   4. Create two subnets for the workspace. Azure Databricks recommends naming each subnet something easily identifiable, such as `private-worker-subnet` or `public-host-subnet`.
   5. **Allow Public Network Access**: Select **Enabled**.
   6. **Required NSG Rules**: Select **No Azure Databricks Rules**.
   7. **Deploy Azure Databricks workspace with NAT Gateway**: Select **No**.

Note

Select **No Azure Databricks Rules** for a classic compute plane Private Link connection only.

### Create a private endpoint

1. Go to **Private endpoints**.
   1. Under **Private endpoints**, click **Add**.
2. Configure the endpoint for `databricks_ui_api`:
   1. **Name:** Enter a descriptive name, such as `private-endpoint-front-end-ui`.
   2. **Target sub-resource:** Select `databricks_ui_api`.
   3. **Virtual network:** Select your workspace VNet.
      - The workspace VNet and its dedicated private endpoint subnet provide a secure, direct network path, allowing your workspace to access its classic compute plane services privately.
   4. **Region:** Verify the region matches your Azure Databricks workspace.

After deployment, proceed to the [Shared Steps](#shared-steps).

### Option 2: Configure an existing workspace
