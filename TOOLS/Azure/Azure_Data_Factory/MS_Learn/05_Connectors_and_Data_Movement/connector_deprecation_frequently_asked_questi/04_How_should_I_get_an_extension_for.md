---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_deprecation_frequently_asked_questi/04_How_should_I_get_an_extension_for"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connector upgrade FAQ - How should I get an extension for the removed version of connectors?

[← What will happen after the connector version removal date?](<03_What_will_happen_after_the_connect.md>) · [How can I leverage the auto-upgrade capability? →](<05_How_can_I_leverage_the_auto_upgrad.md>) · section 4/5 of [Connector upgrade FAQ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Get answers to frequently asked questions about connector upgrade.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In general, we don't recommend customers to request an extension. However, we recognize that, due to various factors, some customers may need more time to complete their upgrades. In such cases, we encourage customers to take full advantage of the service's [automatic upgrade](<../automatic_connector_upgrade.md>) capabilities, which apply at the connector and pipeline activity level. These capabilities effectively grant your workload an extension by automatically upgrading it, thereby preventing failures after the end-of-support date.

It's important to note that the scope of automatic upgrades varies by connector. We strongly recommend reviewing the [criteria](<../automatic_connector_upgrade.md#supported-automatic-upgraded-criteria>) and supported scenarios for each connector to prioritize workloads that require manual upgrades before the end-of-support date, ensuring uninterrupted operations.

While auto-upgraded workloads aren't immediately affected by the announced removal date of the older version, this approach gives customers additional time to evaluate, validate, and transition to the latest GA version without facing unexpected disruptions.

An extension allows the pipeline that relies on the existing removed versions to continue running. However, it won't permit the creation of new workloads, such as linked services, that depend on removed versions.

## If the activity is automatically upgraded, will they still fail after the version removal date?

The auto-upgraded workloads aren't affected by the announced removal date of the older version, giving users additional time to evaluate and transition to the latest GA version without facing immediate failures. Read this [article](<../automatic_connector_upgrade.md>) for more details.
