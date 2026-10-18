---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Transform data using mapping data flows - Prerequisites

[← overview](<_index.md>) · [Create a data factory →](<02_Create_a_data_factory.md>) · section 1/5 of [Tutorial: Transform data using mapping data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flow
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* **Azure subscription**. If you don't have an Azure subscription, create a [free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* **Azure Data Lake Storage Gen2 account**. You use ADLS storage as a *source* and *sink* data stores. If you don't have a storage account, see [Create an Azure storage account](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/create-data-lake-storage-account) for steps to create one.
* **Download MoviesDB.csv [here](https://raw.githubusercontent.com/djpmsft/adf-ready-demo/master/moviesDB.csv).** To retrieve the file from GitHub, copy the contents to a text editor of your choice to save locally as a .csv file. [Upload the file to your storage account](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/storage-quickstart-blobs-portal) in a container named 'sample-data'.
