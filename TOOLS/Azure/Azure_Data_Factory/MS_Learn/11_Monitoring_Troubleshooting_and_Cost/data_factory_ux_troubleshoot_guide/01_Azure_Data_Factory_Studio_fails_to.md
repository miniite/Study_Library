---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_ux_troubleshoot_guide/01_Azure_Data_Factory_Studio_fails_to"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory Studio Issues - Azure Data Factory Studio fails to load

[← overview](<_index.md>) · [Connection failed error in Azure Data Factory Studio →](<02_Connection_failed_error_in_Azure_D.md>) · section 1/3 of [Troubleshoot Azure Data Factory Studio Issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to troubleshoot Azure Data Factory Studio issues.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> The Azure Data Factory Studio officially supports Microsoft Edge and Google Chrome. Using other web browsers could lead to unexpected or undocumented behavior.

### Third-party cookies blocked

Azure Data Factory Studio uses browser cookies to persist user session state and enable interactive development and monitoring experiences. Your browser could block third-party cookies because you're using an incognito session or have an ad blocker enabled. Blocking third-party cookies can cause issues when loading the portal. You could be redirected to a blank page, to 'https://adf.azure.com/accesstoken.html', or could encounter  a warning message saying that third-party cookies are blocked. To solve this problem, enable third-party cookies options on your browser using the following steps:

**Microsoft Edge**

#### Allow all cookies

1. Visit **edge://settings/content/cookies** in your browser.
1. Ensure **Allow sites to save and read cookie data** is enabled and that **Block third-party cookies** option is disabled 

    ![Allow all cookies in Edge](<../../_media/edge_allow_all_cookies_9a03ef.png>)
1. Refresh Azure Data Factory Studio and try again.

#### Only allow Azure Data Factory Studio to use cookies

If you don't want to allow all cookies, you can optionally just allow the Azure Data Factory Studio:

1. Visit **edge://settings/content/cookies**.
1. Under **Allow** section, select **Add** and add **adf.azure.com** site. 

    ![Add ADF UX to allowed sites in Edge](<../../_media/edge_allow_adf_cookies_f1a1a3.png>)
1. Refresh ADF UX and try again.

**Google Chrome**

#### Allow all cookies

1. Visit **chrome://settings/cookies** in your browser.
1. Select **Allow all cookies** option 

    ![Allow All Cookies in Chrome](<../../_media/chrome_allow_all_cookies_aa6ca4.png>)
1. Refresh Azure Data Factory Studio and try again.

#### Only allow Azure Data Factory Studio to use cookies

If you don't want to allow all cookies, you can optionally just allow ADF Studio:
1. Visit **chrome://settings/cookies**.
1. Select **add** under **Sites that can always use cookies** option 

    ![Add ADF UX to allowed sites in Chrome](<../../_media/chrome_only_adf_cookies_1_0fbcde.png>)
1. Add **adf.azure.com** site, check **all cookies** option, and save. 

    ![Allow all cookies from ADF UX site](<../../_media/chrome_only_adf_cookies_2_c91d44.png>)
1. Refresh ADF UX and try again.

---
