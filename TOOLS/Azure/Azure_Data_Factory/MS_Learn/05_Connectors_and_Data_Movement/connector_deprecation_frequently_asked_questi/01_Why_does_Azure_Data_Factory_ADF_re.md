---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_deprecation_frequently_asked_questi/01_Why_does_Azure_Data_Factory_ADF_re"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connector upgrade FAQ - Why does Azure Data Factory (ADF) release new connector versions and ask users to upgrade their existing connectors?

[← overview](<_index.md>) · [What actions should I take? What is the recommended upgrade path? →](<02_What_actions_should_I_take_What_is.md>) · section 1/5 of [Connector upgrade FAQ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Get answers to frequently asked questions about connector upgrade.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

At Azure Data Factory (ADF), we're committed to continually enhancing our platform by improving performance, security and overall user experience. Upgrading connectors is a key part of our efforts to deliver the latest innovations and ensure your data workflows run smoothly. These upgrades offer several important benefits:

 - Improved data ingestion performance for faster processing
 - Seamless native integration with your data sources
 - Better supportability, ensuring quicker response times and bug fixes
 - Enhanced security through a more robust application model

## Which users should be concerned about this?

If your data factory includes any of the connectors listed in the [parent article](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-plan) announcing the **End of Support**, you should plan to migrate to the newer version of the connector or explore alternative solutions before the deprecation/disabled date.

Alternatively, you can check if you have any impacted objects in your data factory by navigating to **Manage → Linked Services** page. If you have any connectors using unsupported versions, an alert icon is displayed beside those linked services.

![Screenshot of the linked services page.](<../../_media/linked_services_page_c75173.png>)

## Where can I see the upgrade notification?

The upgrade notifications were shared across multiple channels,

- Public documentation – Refer [Planned connector deprecations for Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-plan).
- Azure Data Factory Portal – The upgrade warning was displayed as a global banner and on the related linked service page. 

    ![Screenshot of the upgrade warning.](<../../_media/upgrade_warning_525dab.png>) 

- Azure Notification – Notification emails were sent on regular cadence to the impacted subscriptions, detailing the required actions and corresponding timeline.

- Azure Service Health – Your subscription owners will see the upgrade notifications under Azure Service Health → Advisories for all impacted subscriptions.
