---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/secureconnect_provider/02_Set_up_SecureConnect_as_a_provider"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share data behind a firewall with SecureConnect - Set up SecureConnect as a provider

[← How SecureConnect works](<01_How_SecureConnect_works.md>) · [Supported sharing scenarios →](<03_Supported_sharing_scenarios.md>) · section 2/4 of [Share data behind a firewall with SecureConnect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use SecureConnect to share data behind a firewall or private endpoint with OpenSharing recipients without manually allowlisting recipient IPs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/secureconnect-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Setting up SecureConnect involves configuring your storage firewall to allow access and enabling SecureConnect for your metastores and recipients.

### Step 1: Configure your storage firewall

The following instructions assume that your shared assets and provider metastore are in the same region. For the lowest networking costs, keep the region of your shared assets the same as your provider metastore region.

SecureConnect accesses your storage from the serverless data plane over your cloud provider's network, not the public internet.

How you configure access depends on how your storage is protected.

Note

Regardless of the option you choose, verify that your storage allows the Azure Databricks control plane for your region, in addition to any SecureConnect configuration. Unity Catalog reaches your storage from the control plane for metadata operations, so a firewall that blocks the control plane blocks those operations. For the control plane IP addresses for your region, see [Outbound IPs from Azure Databricks control plane](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#outbound).

#### Option 1: Storage without a firewall or private endpoint

If your storage is not behind a firewall or private endpoint, no configuration is required.

#### Option 2: Storage behind a firewall

Allow access by adding the Azure Databricks serverless network identifier to your storage firewall. If your storage is behind a private endpoint, see the following section.

To allow Azure Databricks to access your resources, associate your Azure resource with a network security perimeter in transition mode and add the `AzureDatabricksServerless.{region}` service tag to the allowlist, where `{region}` is the provider's control plane region. See [Configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>).

#### Option 3: Storage behind a private endpoint

Use this option if your shared storage is behind a private endpoint.

An account admin must configure a network connectivity configuration (NCC) and attach it to the metastore that hosts your shared data. For more about NCCs, see [What is a network connectivity configuration (NCC)?](<../../26_Security_compliance/serverless_network_security.md#ncc>).

An NCC attached to a workspace can't be attached to a metastore. An NCC applied to a metastore for OpenSharing applies to all shares attached to the metastore.

Create an NCC and private endpoint rules for your storage account, but *do not* attach the NCC to a workspace. SecureConnect also requires both a `blob` and a `dfs` private endpoint rule, so create a private endpoint rule for each sub-resource type.

See [Configure private connectivity to Azure resources](<../../26_Security_compliance/serverless_private_link/_index.md>) for NCC and private endpoint setup.

Attach the NCC to your OpenSharing metastore:

1. As an Azure Databricks account administrator, go to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the name of the OpenSharing metastore to open its details.
4. Under **OpenSharing Network connectivity configuration (NCC)** click **Edit**.
5. Search for and select the NCC you created for OpenSharing.
6. Click **Save**.

### Step 2: Enable SecureConnect on a metastore

A metastore administrator can configure the metastore so new recipients automatically use SecureConnect. By default, new and existing recipients are not enrolled in SecureConnect. You must configure existing recipients separately. See [Step 3: Enable SecureConnect for individual recipients](#step-3).

To enable SecureConnect on a metastore:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. Click **Settings** in the upper-right corner.
4. Turn on the setting for **Enable SecureConnect for new recipients**.
5. Click **Save**.

### Step 3: Enable SecureConnect for individual recipients

Recipient owners, and users with the `USE_RECIPIENT` privilege, toggle SecureConnect on or off for each recipient. SecureConnect is disabled on a recipient by default, unless the metastore was set to enable it for all new recipients when the recipient was created.

To configure SecureConnect on a recipient:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click the **Recipients** tab.
4. Turn on **SecureConnect** for each desired recipient.

### (Optional) Step 4: Restrict open recipient access with IP ACLs

For open recipients, you can restrict which client IP addresses are allowed to reach SecureConnect using IP access lists. IP ACLs apply only to open recipients.

With SecureConnect, IP ACLs apply to both OpenSharing endpoint access and storage access. Without SecureConnect, IP ACLs restrict only OpenSharing endpoint access; storage URLs remain reachable from any client IP.

For setup instructions, see [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../access_list.md>).

Note

IP ACL changes for SecureConnect-enabled open recipients can take up to 10 minutes to take effect.
