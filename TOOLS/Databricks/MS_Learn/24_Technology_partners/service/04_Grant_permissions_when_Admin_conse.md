---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/service/04_Grant_permissions_when_Admin_conse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Publish to the Power BI service from Azure Databricks - Grant permissions when Admin consent is disabled

[← Manually connect to Azure Databricks as a data source](<03_Manually_connect_to_Azure_Databric.md>) · [Set up M2M OAuth →](<05_Set_up_M2M_OAuth.md>) · section 4/6 of [Publish to the Power BI service from Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Publish Azure Databricks tables and schemas to Power BI semantic models from the Azure Databricks UI, or manually connect to Azure Databricks as a Power BI data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When admin consent is disabled, users are unable to request approval for applications requiring permissions. This might occur if user consent is blocked or limited to verified publishers in the Microsoft Entra admin center, and admin consent requests are not permitted.

To allow users to request permission to publish to the Power BI service, you must be either a *Global Admin* or a *Cloud Application Admin* to enable and approve consent requests.

### Step 1: Turn on Admin consent requests

A Global Admin or Cloud Application Admin must first enable admin consent requests:

1. In the Microsoft Entra admin center, navigate to **Consent and permissions**.
2. Click **Admin consent settings** from the sidebar.
3. Toggle **Admin consent requests** to **Yes**.
4. (Optional) To designate reviewers who can help evaluate consent requests, select **Add users** under **Reviewers**. Note that while reviewers can evaluate requests, only a Global Administrator can grant final admin consent.
5. Configure **Consent requests expire after (days)** to set how long consent requests remain valid before expiring.
6. Users can now submit consent requests for the Power BI service.

### Step 2: Approve consent request from user

After a user submits a consent request, a Global Admin or a Cloud Application Admin must approve the request:

1. In the Microsoft Entra admin center, click **Admin consent requests** on the sidebar.
2. Select the **Databricks Dataset Publishing Integration** request.
3. Click **Review permissions and consent**.
4. Sign in with your Microsoft Entra ID and click **Accept**.

The user requesting access to Power BI can now publish to the Power BI service.
