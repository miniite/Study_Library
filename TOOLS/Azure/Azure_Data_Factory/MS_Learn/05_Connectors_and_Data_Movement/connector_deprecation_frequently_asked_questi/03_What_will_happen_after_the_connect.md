---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_deprecation_frequently_asked_questi/03_What_will_happen_after_the_connect"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connector upgrade FAQ - What will happen after the connector version removal date?

[← What actions should I take? What is the recommended upgrade path?](<02_What_actions_should_I_take_What_is.md>) · [How should I get an extension for the removed version of connectors? →](<04_How_should_I_get_an_extension_for.md>) · section 3/5 of [Connector upgrade FAQ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Get answers to frequently asked questions about connector upgrade.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are three key deadlines outlined in our documentation:

1. **End of Support Announcement:**  This period serves as a recommended upgrade window. You're encouraged to upgrade your connectors to the latest version during this time and engage with the Microsoft team if you encounter any blockers.  

    - New linked services can't use connector unsupported versions, but existing linked services using connector unsupported versions continue to work.

1. **End of Support (EOS) date:**  At this point, the connector is officially deprecated and no longer supported. Your data factories using connector unsupported versions continue to operate, we won't intentionally fail any pipelines. However, the deprecation takes effect with the following:

    - No bug fixes will be provided.
    - No new features will be added.
    - Microsoft reserves the right to disable the connector if a critical security vulnerability (CVE) is identified.

1. **Version removed:** After this date, pipelines using connector removed versions will start to fail if it is not automatically upgraded. All pipelines relying on connector removed versions will start to fail as the service stop all traffic on removed version drivers. 
 
    - New features and bug fixes are only available on the new connector version.  
    - If your activity has been automatically upgraded by the service, your pipelines that rely on the removed versions continue to run, giving users additional time to evaluate and transition to the latest GA version without facing immediate failures.
