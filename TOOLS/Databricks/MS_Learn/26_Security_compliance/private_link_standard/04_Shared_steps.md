---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/private_link_standard/04_Shared_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure classic compute plane private connectivity to Azure Databricks - Shared steps

[← Option 2: Configure an existing workspace](<03_Option_2_Configure_an_existing_wor.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure classic compute plane private connectivity to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Configure Azure Private Link for classic compute plane private connectivity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Verify DNS

If you use the built-in Azure private DNS integration, Azure automatically creates a DNS address record for your workspace.

1. Verify private DNS zone records:
   1. In the Azure portal, search for and navigate to the **Private DNS zone** named `privatelink.azuredatabricks.net`.
   2. Verify the following `A` records exist and point to the private IP addresses of your endpoints:
      1. **Workspace UI/API record**:
         - **Name**: Your unique workspace ID, like `adb-xxxxxxxxxxxxxxxx.x`
         - **Value**: The private IP address of your `databricks_ui_api` private endpoint.
      2. **Browser authentication record**:
         - **Name**: `pl-auth.<your_region>`. This record name is required for the UI to complete the authentication process. You must follow the format so the `pl-auth` DNS name can resolve to your private endpoints properly.
         - **Value**: The private IP address of your `browser_authentication` private endpoint.

Note

Compute resources in your workspace VNet must resolve the workspace URL to the private endpoint IP, not a public IP. Link the `privatelink.azuredatabricks.net` private DNS zone to your workspace VNet, or configure DNS forwarding if you use a hub-and-spoke architecture. For custom DNS guidance, see [Custom DNS best practices for Azure Databricks workspace virtual networks](<../custom_dns/_index.md>).

### Verify the classic compute plane Private Link connection

Verify the classic compute plane Private Link connection by launching a cluster.

1. Log in to your Azure Databricks workspace.
2. Go to **Compute** in the sidebar.
3. Click **Create compute**, give it a name, and click **Create**.

The cluster launch can take several minutes. A successful cluster start is a good first check, but you must run a simple query or notebook command to fully confirm that the connection works.

- **If the cluster fails to start** after 10-15 minutes and the cluster event log shows an error like `Cluster terminated. Reason: Control Plane Request Failure`, your Private Link setup is misconfigured. Review the steps on this page to troubleshoot the issue.
