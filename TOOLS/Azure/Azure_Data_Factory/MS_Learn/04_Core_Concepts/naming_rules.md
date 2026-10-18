---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/naming_rules"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/naming-rules"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory - naming rules

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/naming-rules)

<!-- explainer:start -->
> **From Microsoft Learn** - Describes naming rules for Data Factory entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/naming-rules](https://learn.microsoft.com/en-us/azure/data-factory/naming-rules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

The following table provides naming rules for Data Factory artifacts.

| Name | Name Uniqueness | Validation Checks |
|:--- |:--- |:--- |
| Data factory | Unique across Microsoft Azure. Names are case-insensitive, that is, `MyDF` and `mydf` refer to the same data factory. |<ul><li>Each data factory is tied to exactly one Azure subscription.</li><li>Object names must start with a letter or a number, and can contain only letters, numbers, and the dash (-) character.</li><li>Every dash (-) character must be immediately preceded and followed by a letter or a number. Consecutive dashes aren't permitted in container names.</li><li>Name can be 3-63 characters long.</li></ul> |
| Linked services/Datasets/Pipelines/Data Flows | Unique within a data factory. Names are case-insensitive. |<ul><li>Object names must start with a letter.</li><li>The following characters aren't allowed: “.”, “+”, “?”, “/”, “<”, ”>”,”*”,”%”,”&”,”:”,”\\”</li><li>Dashes ("-") aren't allowed in the names of linked services, data flows, and datasets.</li></ul>  |
| Integration Runtime |Unique within a data factory. Names are case-insensitive. |<ul><li>Integration runtime Name can contain only letters, numbers, and the dash (-) character.</li><li>The first and last characters must be a letter or number. Every dash (-) character must be immediately preceded and followed by a letter or a number.</li><li>Consecutive dashes aren't permitted in integration runtime name. </li></ul> |
| Data flow transformations | Unique within a data flow. Names are case-insensitive | <ul><li>Data flow transformation names can only contain letters and numbers</li><li>The first character must be a letter. </li></ul> |
| Resource Group |Unique across Microsoft Azure. Names are case-insensitive. | For more info, see [Azure naming rules and restrictions](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/naming-and-tagging#resource-naming). |
| Pipeline parameters & variable  |Unique within the pipeline. Names are case-insensitive. | <ul><li>Validation check on parameter names and variable names is limited to uniqueness because of backward compatibility reason.</li><li>When use parameters or variables to reference entity names, for example linked service, the entity naming rules apply.</li><li>A good practice is to follow data flow transformation naming rules to name your pipeline parameters and variables.</li></ul> |

## Related content

Learn how to create data factories by following step-by-step instructions in [Quickstart: create a data factory](<../02_Quickstarts/quickstart_create_data_factory.md>) article.
