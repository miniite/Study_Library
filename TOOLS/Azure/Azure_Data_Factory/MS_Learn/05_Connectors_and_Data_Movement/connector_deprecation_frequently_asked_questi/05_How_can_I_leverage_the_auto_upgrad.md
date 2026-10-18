---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_deprecation_frequently_asked_questi/05_How_can_I_leverage_the_auto_upgrad"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connector upgrade FAQ - How can I leverage the auto-upgrade capability?

[← How should I get an extension for the removed version of connectors?](<04_How_should_I_get_an_extension_for.md>) · [overview ↑](<_index.md>) · section 5/5 of [Connector upgrade FAQ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Get answers to frequently asked questions about connector upgrade.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As the service provides the auto-upgrade capabilities within a list of connectors, each connector has different supported scopes. To ensure that your workload can benefit from this capability, make sure that your configurations or the capabilities used in the impacted connectors are supported by auto-upgrade. You can find more details from the [table](<../automatic_connector_upgrade.md#supported-automatic-upgraded-criteria>) for the individual connector that is planned for the automatic upgrade. The automatic upgrade is triggered from service side in a regular cadence depends on the service release plan as long as your workload meets criteria.  

While compatibility mode offers flexibility, we strongly encourage users to upgrade to the latest GA version as soon as possible to benefit from ongoing improvements, optimizations, and full support.

## How do I know which workload has been automatically upgraded?

You can identify which activities have been automatically upgraded by inspecting the activity output, where relevant upgraded information is recorded. The examples below show the upgraded information in various activity outputs. You can find the payload examples from this [article](<../automatic_connector_upgrade.md>).

## If my workload is automatically upgraded by the service, how much additional time can I get to upgrade to v2?

There are no plans to disable workloads that have been automatically upgraded. However, please note that no bug fixes or new features are available for these workloads.

## What should I do if I encounter the feature gaps and errors/ bugs that are preventing me from upgrading to the latest connector version?

If you encounter any feature gaps while upgrading the connector to latest versions, please review our connector documentation to check if it’s a known limitation. 

If you encounter any errors or bugs while upgrading to the latest connector versions, please contact our Microsoft support team and open a support ticket. Be sure to include detailed information about the connector, the error encountered, and your use case.

## Related content

- [Connector overview](<../connector_overview/_index.md>)  
- [Connector lifecycle overview](<../connector_lifecycle_overview.md>) 
- [Connector upgrade guidance](<../connector_upgrade_guidance.md>) 
- [Connector upgrade advisor](<../connector_upgrade_advisor.md>)  
- [Connector release stages and timelines](<../connector_release_stages_and_timelines.md>)
