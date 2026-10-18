---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_firewall_config/01_Configure_an_Azure_network_securit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a firewall for serverless compute access - Configure an Azure network security perimeter for Azure storage accounts

[← overview](<_index.md>) · [Configure access to other resources using outbound IP addresses →](<02_Configure_access_to_other_resource.md>) · section 1/2 of [Configure a firewall for serverless compute access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Configure firewalls so Azure Databricks serverless compute can reach your S3, Azure storage, Google Cloud, and other firewalled resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An Azure network security perimeter (NSP) is a built-in Azure feature that creates a logical isolation boundary for your platform-as-a-service (PaaS) resources. When you associate your storage accounts with an NSP, you manage network traffic centrally with a simplified rule set instead of maintaining complex lists of individual IP addresses or subnet IDs. This section describes how to configure an NSP to control serverless compute access to your Azure storage accounts using the Azure portal.

NSP supports access from serverless SQL warehouses, jobs, notebooks, Lakeflow pipelines, and model serving endpoints.

Important

Azure storage accounts that allowlist Azure Databricks serverless subnet IDs can no longer connect. To allow serverless compute to reach your storage, onboard the storage account to a network security perimeter and allowlist the `AzureDatabricksServerless` service tag. Otherwise, serverless compute returns a `403 Forbidden` error when it tries to access your storage.

### Key benefits

Using NSP for Azure Databricks serverless outbound traffic improves your security posture while significantly reducing operational overhead:

| Benefit | Description |
| --- | --- |
| Cost savings | Traffic sent over service endpoints stays on the Azure backbone and incurs no data processing charges. |
| Simplified management | Azure Databricks recommends using a regional service tag to limit access to a specific region, for example, `AzureDatabricksServerless.EastUS2`. All communication is routed over the Azure backbone. If workspaces in many regions need access, you can use multiple regional service tags. For the complete list of supported Azure regions, see [Azure Databricks regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions). |
| Centralized security management | Manage serverless access for all of your Azure storage accounts in a single NSP profile, rather than maintaining separate IP allowlists on each storage account. |

### Supported Azure services

The `AzureDatabricksServerless` service tag is supported only for NSP inbound rules targeting Azure Storage (including ADLS Gen2) in the workspace's region.

### Requirements

Before you begin, you must meet the following requirements:

- You must be an Azure Databricks account administrator.
- You must have Contributor or Owner permissions on the Azure resource you want to configure.
- You must have permission to create network security perimeter resources in your Azure subscription.
- Your Azure Databricks workspace and Azure resources must be in the same Azure region for optimal performance and to avoid cross-region data transfer charges.

### Create a network security perimeter and note the profile ID

To create the perimeter and note its profile ID, do the following:

1. Sign in to the [Azure portal](https://portal.azure.com/?Microsoft_Azure_NetworkSecurityPerimeter=buddy3#home).
2. In the search box at the top, enter **Network security perimeters** and select it from the results.
3. Click **+ Create**.
4. On the **Basics** tab, enter the following information:

   - **Subscription**: Select your Azure subscription.
   - **Resource group**: Select an existing resource group or create one.
   - **Name**: Enter a name for your NSP (for example, `databricks-nsp`).
   - **Region**: Select the region for your NSP. The region must match your Azure Databricks workspace region and the region of your Azure storage account.
   - **Profile name**: Enter a profile name (for example, `databricks-profile`).
5. Click **Review + create**, then **Create**.
6. After the NSP is created, go to it in the Azure portal.
7. In the left sidebar, go to **Settings** > **Profiles**.
8. Create or select your profile (for example, `databricks-profile`).
9. Copy the **Resource ID** for the profile. You need this ID to associate resources programmatically.

   Tip

   Save the profile ID in a secure location. You must have it available if you want to associate resources using the Azure CLI or API instead of the Azure portal.

### Associate your storage account with NSP in transition mode

You must associate each Azure storage account that you want to access from Azure Databricks serverless compute with your NSP profile by following the steps below:

1. Go to your network security perimeter in the Azure portal.
2. In the left sidebar, go to **Associated resources** under **Settings**.
3. Click **+ Add** > **Associate resources with an existing profile**.
4. Select the profile you created in Step 1 (for example, `databricks-profile`).
5. Click **Associate**.
6. In the resource selection pane, filter by `Microsoft.Storage/storageAccounts` to associate an Azure Data Lake Storage Gen2 account.
7. Select your storage accounts from the list.
8. Click **Associate** at the bottom of the pane.

**Verify transition mode:**

1. In the NSP, go to **Settings** > **Associated resources**.
2. Locate your storage account in the list.
3. Verify that the **Access Mode** column shows **Transition**. Transition is the default mode.

Note

Remain in transition mode to maintain compatibility with your existing network setup while benefiting from simplified rule management. See [Network security perimeter limitations](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security-perimeter#limitations).

Transition mode evaluates NSP rules first. If no NSP rule matches the incoming request, the system falls back to the resource's existing firewall rules.

### Add an inbound access rule for Azure Databricks serverless compute

You must create an inbound access rule in your NSP profile to allow traffic from Azure Databricks serverless compute to your Azure resources.

1. Go to your network security perimeter in the Azure portal.
2. In the left sidebar, go to **Settings** > **Profiles**.
3. Select your profile (for example, `databricks-profile`).
4. Under **Settings** click **Inbound access rules**.
5. Click **+ Add**.
6. Configure the rule:
   - **Rule name**: Enter a descriptive name (for example, `allow-databricks-serverless`).
   - **Source Type**: Select **Service Tag**.
   - **Allowed Sources**: Select **AzureDatabricksServerless.[your\_workspace\_region]** (for example, `AzureDatabricksServerless.EastUS2`). Using a regional tag limits access to Azure Databricks IPs in your workspace's region, which reduces exposure compared to the global tag.
7. Click **Add**.

Tip

Azure Databricks recommends using a regional service tag (`AzureDatabricksServerless.[your_workspace_region]`) for tighter security. Allowlisting the global tag `AzureDatabricksServerless` allows access from all Azure Databricks regions. If workspaces in many regions need access to your storage, you can use multiple regional service tags.

If you use region-scoped service tags, note that some region endpoints may reside in a different Azure region than the primary storage endpoint. For example, a workspace in Japan East has its secondary artifact storage in Japan West. In this case, you must add a service tag for the secondary region as well. To review the FQDNs for your workspace's region, see [Metastore, artifact Blob storage, system tables storage, log Blob storage, and Event Hubs endpoint IP addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#metastore-etc).

### Verify the configuration

After configuring your NSP, verify that Azure Databricks serverless compute can access your storage and monitor NSP activity.

**Test access from serverless compute**

1. Go to your Azure resource in the Azure portal.
2. Go to **Security + networking** > **Networking**.
3. Verify that the resource shows an association with your network security perimeter.
4. Verify that the status shows **Transition mode**.
5. View the inbound rules associated with your profile to confirm that the `AzureDatabricksServerless` rule is listed (either regional or global).
6. In your Azure Databricks workspace, use serverless compute to run a test query against your resource. Serverless compute accesses cloud storage through a Unity Catalog external location, not through storage credentials set in Spark properties. Confirm that an external location covers the path and that you have the `READ FILES` privilege on it. The following example lists an ADLS Gen2 path:

   ```sql
   LIST 'abfss://container@storageaccount.dfs.core.windows.net/path/to/data';
   ```

   If the command succeeds, your NSP allows serverless compute to reach the resource. For instructions on creating an external location, see [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<../../06_Data_guides/external_locations_adls/_index.md>).

**Monitor NSP activity**

To monitor the connection attempts that NSP rules allow or deny, configure diagnostic settings on your network security perimeter, not on the individual resource. Resource logs, such as the Azure Storage `StorageRead` and `StorageWrite` categories, record data access but do not record NSP rule evaluation.

1. In the Azure portal, go to your network security perimeter.
2. Go to **Monitoring** > **Diagnostic settings**.
3. Click **+ Add diagnostic setting**.
4. Select the network security perimeter log categories you want to monitor, such as the allowed and denied public inbound and outbound access logs.
5. Select a destination:
   - **Log Analytics workspace** (recommended for querying and analysis)
   - **Storage account** (for long-term archival)
   - **Event Hub** (for streaming to external systems)
6. Click **Save**.

Tip

Network security perimeter diagnostic logs show which requests each NSP rule allowed or denied. In transition mode, the logs indicate whether each request was allowed by an NSP rule or fell back to the resource firewall. For the full list of log categories and their schema, see [Azure network security perimeter diagnostic logs](https://learn.microsoft.com/en-us/azure/private-link/network-security-perimeter-diagnostic-logs).

**Understanding NSP access modes**

NSP supports two access modes: **transition mode** and **enforced mode**. Azure Databricks recommends remaining in transition mode indefinitely for most use cases.

**Transition mode** (recommended):

- Evaluates NSP rules first, then falls back to resource firewall rules if no NSP rule matches.
- Allows you to use NSP alongside existing network configurations.
- Compatible with service endpoints, classic compute configurations, and public network traffic patterns.

**Enforced mode** (not recommended for most customers):

- Bypasses resource firewall rules, blocking all traffic that doesn't match an NSP rule. Enforced mode affects not only Azure Databricks but also any other services you've allowed through your resource firewall—those services must have been onboarded to NSP to continue working.
- Remain in transition mode if you use service endpoints to connect to storage from any Azure Databricks workspaces.

Note

After you associate a resource with a network security perimeter, keep the resource's **Public network access** setting on **Enabled from selected networks**. Do not set it to **Secured by Perimeter**, even though Azure recommends **Secured by Perimeter** for resources in a perimeter.

With **Secured by Perimeter**, serverless compute cannot access external locations backed by that resource, and requests fail with a `PERMISSION_DENIED` error, such as `Request for user delegation key is not authorized`. Keeping the resource on **Enabled from selected networks** with the perimeter in transition mode preserves serverless access while the perimeter evaluates traffic.
