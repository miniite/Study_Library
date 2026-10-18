---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_deprecation_frequently_asked_questi/02_What_actions_should_I_take_What_is"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connector upgrade FAQ - What actions should I take? What is the recommended upgrade path?

[← Why does Azure Data Factory (ADF) release new connector versions and ask users to upgrade their existing connectors?](<01_Why_does_Azure_Data_Factory_ADF_re.md>) · [What will happen after the connector version removal date? →](<03_What_will_happen_after_the_connect.md>) · section 2/5 of [Connector upgrade FAQ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Get answers to frequently asked questions about connector upgrade.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-frequently-asked-questions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your upgrade path may vary depending on the connector:

1. **Review the differences** – Upgrading your connector may or may not be straightforward. We recommend first reviewing our connector [documentation](https://learn.microsoft.com/en-us/azure/data-factory/connector-deprecation-plan#overview), which highlights the differences between versions and offers detailed upgrade guidance.
2. **Migrate to the new connector version** – For connectors with updated versions, we strongly recommend migrating to the latest version.
3. **If you're blocked from upgrading** – If you're unable to upgrade to the new connector version, determine whether it's due to a feature gap or an error/bug with the new connector version. Then follow the instructions outlined under [question 6](#what-should-i-do-if-i-encounter-the-feature-gaps-and-errors-bugs-that-are-preventing-me-from-migrating-to-the-new-connectors) to contact us.
