---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_upgrade_your_azure_data_factory_pipeli/01_Why_upgrade_to_Fabric_Data_Factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade to Fabric Data Factory - Why upgrade to Fabric Data Factory

[← overview](<_index.md>) · [Get started →](<02_Get_started.md>) · section 1/6 of [Upgrade to Fabric Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Upgrade your Azure Data Factory to Fabric at your own pace. Explore the benefits and get started with View in Fabric (Preview).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fabric Data Factory is built on the same underlying engine and connector library as Azure Data Factory. The shell changed; the engine didn't—so your pipelines feel familiar from day one, and you gain everything Fabric adds around them: OneLake as a single source of truth, Dataflow Gen2, built-in Git-based CI/CD without ARM-template friction, Copilot-assisted development, and a growing set of AI-powered capabilities.

![Screenshot showing the Azure Data Factory migration assessment results.](<../../_media/do_more_with_data_factory_1209f3.png>)

As you upgrade, three things stay true:

- **Nothing breaks.** Your Azure Data Factory pipelines keep running exactly as they do today, on the same pricing, fully supported. There's no forced upgrade and no deadline.
- **You're in control.** Every step is initiated by you. Nothing moves until you choose, and you can pause or step back at any point.
- **You don't lose anything by looking.** Bringing your factory into Fabric is reversible—nothing is upgraded, switched, or billed until you decide to upgrade intentionally.

Azure Data Factory remains the trusted foundation you rely on today. While it remains fully supported and available, future innovation is being built into Fabric Data Factory. You can move on your own timeline, but the value and innovation make the Fabric journey compelling.
