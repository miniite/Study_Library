---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/firewall_rules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/resources/firewall-rules"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure domain name firewall rules

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/resources/firewall-rules)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure domain name firewall rules for Azure Databricks workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/resources/firewall-rules](https://learn.microsoft.com/en-us/azure/databricks/resources/firewall-rules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your corporate firewall blocks traffic based on domain names, you must allow HTTPS and WebSocket traffic to Azure Databricks domain names to ensure access to Azure Databricks resources. You can choose between two options, one more permissive but easier to configure, the other specific to your workspace domains.

## Option 1: Allow traffic to `*.azuredatabricks.net`

Update your firewall rules to allow HTTPS and WebSocket traffic to `*.azuredatabricks.net` (or `*.databricks.azure.us` if your workspace is an Azure Government resource). This is more permissive than option 2, but it saves you the effort of updating firewall rules for each Azure Databricks workspace in your account.

## Option 2: Allow traffic to your Azure Databricks workspaces only

If you choose to configure firewall rules for each workspace in your account, you must:

1. Identify your workspace domains.

   Every Azure Databricks resource has two unique domain names. You can find the first by going to the Azure Databricks resource in the Azure Portal.

   ![Workspace URL](<../_media/azure_workspace_url_6dbcf6_df5812.png>)

   The **URL** field displays a URL in the format `https://adb-<digits>.<digits>.azuredatabricks.net`, for example `https://adb-1666506161514800.0.azuredatabricks.net`. Remove `https://` to get the first domain name.

   The second domain name is exactly the same as the first, except that it has an `adb-dp-` prefix instead of `adb-`. For example, if your first domain name is `adb-1666506161514800.0.azuredatabricks.net`, the second domain name is `adb-dp-1666506161514800.0.azuredatabricks.net`.
2. Update your firewall rules.

   Update your firewall rules to allow HTTPS and WebSocket traffic to the two domains identified in step 1.

## Allow traffic to CDN domains for UI assets

The Azure Databricks UI loads static assets, like CSS, JavaScript, and images, from Content Delivery Network (CDN) domains. Selectively blocking asset types, like allowing JavaScript but blocking CSS or font files, can break the UI.

To keep the UI working, allow all asset types from CDN domains.

- `https://databricks-ui-assets-v2-gsd4bmhzapcyenec.b02.azurefd.net` - Azure Databricks UI assets
- `https://ui-assets.azuredatabricks.net` - Azure Databricks UI assets
- `https://*.cloud.databricksusercontent.com` - Notebook assets

### Firewall configuration recommendations

- Apply the same rules across all listed CDN domains.
- Avoid selective filtering of CSS, JavaScript, images, or font files.
- Allow HTTPS (port 443) to all CDN domains.
- For a complete list of required ports, see [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region).
