---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/sap_change_data_capture_introduction_architec"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview and architecture of the SAP CDC capabilities

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the SAP change data capture (CDC) capabilities in Azure Data Factory and understand its architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

> **Important**
> A recent update of SAP Note 3255746 announces a security patch that blocks incoming calls to the ODP RFC API from third-party clients including Azure Data Factory’s SAP CDC connector. We advise customers to review this note for potential impacts before installing it in their SAP system. More information can be found in SAP notes 3255746 and 3439624.
>
> For more details, including timelines, see the [SAP ODP FAQ](https://aka.ms/adfsapcdcupdate-odpfaq).

Microsoft Fabric offers various alternatives to the SAP CDC connector in Azure Data Factory that are not affected by SAP Note 3255746, including: 
- **Mirroring for SAP Datasphere in Fabric (Generally Available)**: Provides an SAP supported way to export data via SAP Datasphere premium outbound integration and continuously mirror it into Microsoft Fabric for analytics and AI scenarios. Details can be found [here](https://learn.microsoft.com/en-us/fabric/mirroring/sap).
- **SAP Business Data Cloud Connect for Microsoft Fabric (Announced at Microsoft Ignite 2025, available later this year)**: An SAP and Microsoft jointly announced approach that enables customers to share data between SAP Business Data Cloud and Microsoft Fabric for analytics. Please review the SAP terms and conditions regarding limitations on using this data in downstream data solutions. Please see the joint announcement here: [SAP and Microsoft accelerate business insights and AI innovation with SAP Business Data Cloud Connect for Microsoft Fabric](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/SAP-and-Microsoft-accelerate-business-insights-and-AI-innovation/ba-p/5172482).
- **Copy Job in Fabric for SAP with ABAP Add-on (publicly available at Microsoft Build 2026)**: An extraction option based on an ABAP Add-on provided by Microsoft that enables customers to incrementally copy SAP data into external targets, which is not using the ODP RFC API.
- **Third Party partner solutions with Open Mirroring in Fabric**: SAP certified partner offerings provide alternative integration paths for extracting and integrating SAP data into Microsoft Fabric. For details, see: [Open Mirroring Partner Ecosystem](https://learn.microsoft.com/en-us/fabric/mirroring/open-mirroring-partners-ecosystem).

## Sections (read in order)

1. [Introduction + Data extraction needs](<01_Introduction_Data_extraction_needs.md>)
2. [SAP CDC capabilities](<02_SAP_CDC_capabilities.md>)
3. [How to use the SAP CDC capabilities](<03_How_to_use_the_SAP_CDC_capabilitie.md>)
4. [The SAP CDC architecture](<04_The_SAP_CDC_architecture.md>)
