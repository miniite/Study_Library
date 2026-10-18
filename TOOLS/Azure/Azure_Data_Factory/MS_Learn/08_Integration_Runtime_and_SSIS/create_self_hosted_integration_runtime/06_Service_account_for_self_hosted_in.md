---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/06_Service_account_for_self_hosted_in"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and configure a self-hosted integration runtime - Service account for self-hosted integration runtime

[← Install and register a self-hosted IR from Microsoft Download Center](<05_Install_and_register_a_self_hosted.md>) · [High availability and scalability →](<07_High_availability_and_scalability.md>) · section 6/11 of [Create and configure a self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn how to create a self-hosted integration runtime in Azure Data Factory and Azure Synapse Analytics, which lets pipelines access data stores in a private network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The default log on service account of the self-hosted integration runtime is **NT SERVICE\DIAHostService**. You can see it in **Services -> Integration Runtime Service -> Properties -> Log on**.

![Service account for self-hosted integration runtime](<../../_media/shir_service_account_68e80b.png>)

Make sure the account has the permission of Log on as a service. Otherwise self-hosted integration runtime can't start successfully. You can check the permission in **Local Security Policy -> Security Settings -> Local Policies -> User Rights Assignment -> Log on as a service**

![Screenshot of Local Security Policy - User Rights Assignment](<../../_media/shir_service_account_permission_dd016a.png>)

![Screenshot of Log on as a service user rights assignment](<../../_media/shir_service_account_permission_2_8c9468.png>)

## Notification area icons and notifications

If you move your cursor over the icon or message in the notification area, you can see details about the state of the self-hosted integration runtime.

![Notifications in the notification area](<../../_media/system_tray_notifications_661970.png>)
