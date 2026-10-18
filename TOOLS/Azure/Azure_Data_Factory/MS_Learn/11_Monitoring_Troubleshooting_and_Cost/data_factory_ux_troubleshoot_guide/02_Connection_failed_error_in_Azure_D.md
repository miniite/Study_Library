---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_ux_troubleshoot_guide/02_Connection_failed_error_in_Azure_D"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory Studio Issues - Connection failed error in Azure Data Factory Studio

[← Azure Data Factory Studio fails to load](<01_Azure_Data_Factory_Studio_fails_to.md>) · [Change linked service type warning message in datasets →](<03_Change_linked_service_type_warning.md>) · section 2/3 of [Troubleshoot Azure Data Factory Studio Issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to troubleshoot Azure Data Factory Studio issues.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sometimes you might see a "Connection failed" error in Azure Data Factory Studio similar to the screenshot, for example, after clicking **Test Connection** or **Preview**. It means the operation failed because your local machine couldn't connect to the ADF service.

![Connection failed](<../../_media/connection_failed_012eac.png>)

To resolve the issue, you can first try the same operation with InPrivate browsing mode in your browser.

If it’s still not working, find the **server name**  from the error message (in this example, **dpnortheurope.svc.datafactory.azure.com**), then type the **server name** directly in the address bar of your browser. 

- If you see 404 in the browser, it usually means your client side is ok and the issue is at ADF service side. File a support ticket with the **Activity ID** from the error message.

    ![Resource not found](<../../_media/status_code_404_030060.png>)

- If you don't see 404 or you see similar error to the following in the browser, it usually means you have some client-side issue. Further follow the troubleshooting steps.

    ![Client-side error](<../../_media/client_side_error_bb4b3b.png>)

To troubleshoot further, open **Command Prompt** and type `nslookup dpnortheurope.svc.datafactory.azure.com`. A normal response should look like this:

![Command response 1](<../../_media/command_response_1_80b97d.png>)

- If you see a normal Domain Name Service (DNS) response, contact your local IT support to check the firewall settings.  Be sure HTTPS connections to this host name aren't blocked. If the issue persists, file a support ticket with ADF providing the **Activity ID** from the error message.

- A DNS response differing from the normal response above might also mean a problem exists with your DNS server when resolving the DNS name. Changing your DNS server (for example, to Google DNS 8.8.8.8) could work around the issue in that case. 

- If the issue persists, you could further try `nslookup datafactory.azure.com` and `nslookup azure.com` to see at which level your DNS resolution is failed and submit all information to your local IT support or your ISP for troubleshooting. If they believe the issue is still at Microsoft side, file a support ticket with the **Activity ID** from the error message.

    ![Command response 2](<../../_media/command_response_2_147efd.png>)
