---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless_quotas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/serverless-quotas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute quotas

**Learn page** · `limits-and-quotas` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/serverless-quotas)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about quotas for serverless compute version of the Azure Databricks platform architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/serverless-quotas](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/serverless-quotas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless quotas are a safety measure for [serverless compute](<../17_Architecture/high_level_architecture.md#serverless>). Quotas are enforced on serverless compute for notebooks, jobs, Lakeflow pipelines, and for [serverless SQL warehouses](<serverless.md>).

Quotas are measured in Databricks Units (DBUs) per hour. A DBU is a normalized unit of processing power on the Databricks platform used for measurement and pricing purposes. See [the pricing page](https://www.databricks.com/product/azure-pricing).

## Quotas for serverless compute for notebooks, jobs, and Lakeflow pipelines

Serverless compute for notebooks, jobs, and Lakeflow pipelines includes a scale-up limit that imposes a maximum cost per workload per hour. Because this limit is enforced per workload, it does not prevent you from launching new jobs or notebooks using serverless compute.

For information about your account's serverless scale-up limits, contact your Azure Databricks account team.

## Quotas for serverless SQL warehouses

Quotas for serverless SQL warehouses restrict the number of serverless compute resources a customer can have at a time. This quota is enforced at the regional level for all workspaces in your account.

When you reach your serverless quota in a region, workspaces cannot launch new serverless SQL warehouses. Reaching this limit does **not** terminate existing SQL warehouses in the region. However, if you reach the limit, Azure Databricks prevents increasing the number of compute resources in the warehouse.

There are initial default quotas for accounts, but Databricks automatically proactively increases quotas based on your type of account and how you use Azure Databricks. Databricks intends to prevent typical customers from reaching quota limits during normal usage.

Quotas are not intended as a capacity planning mechanism and are not a general purpose way to manage or limit spend.

## Increase serverless quota

1. Go to the **Help + support** section of the Azure Portal. For example, click the icon under **Azure services**.

   ![Getting to the Help + Support section of Azure portal](<../_media/serverless_quotas_azure_help_316475_4083b4.png>)
2. On this page, click **Create a support request**.

   ![The Help + Support section of Azure portal](<../_media/serverless_quotas_azure_help_page_47985d_e98a0d.png>)
3. Enter the following on the request form:

   - Set the **Summary** to **quota**.
   - Set the **Issue type** to **Service and subscription limits (quotas)**.
   - Set the **Subscription** to your own Azure subscription.
   - Set the **Quota** type to **Azure Databricks Serverless**.

   ![File a request](<../_media/serverless_quotas_azure_request_1220bc_fd3cac.png>)
4. Click **Next**.
5. In the page that appears, under **Problem details**, click the blue text **Enter details**.
6. The **Quota details** form appears to the right. Set the workspace region and your quota request as the total (not the increase amount) as a number that represents the maximum Databricks Units per hour (DBUs/hour). Clarify whether you are requesting a quota increase for serverless SQL warehouses or serverless compute for notebooks, jobs, and Lakeflow pipelines.

   Important

   If you got an error message that you exceeded your serverless quota, review the error message. Request a quota number at least as high as the DBUs/hour number that the error message mentioned that you tried to use.

   ![Enter region and DBUs/hour](<../_media/serverless_quotas_azure_dbus_a7e40c_4570c3.png>)
7. Below the **Quota details** form, click **Save and continue**.
8. Wait for an email response. In some cases, it could take several business days.

Note

You cannot use this process to lower your account's serverless quota.
