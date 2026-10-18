---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_private/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data securely by using mapping data flow - Prerequisites

[← overview](<_index.md>) · [Create a data factory →](<02_Create_a_data_factory.md>) · section 1/6 of [Transform data securely by using mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* **Azure subscription**. If you don't have an Azure subscription, create a [free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* **Azure storage account**. You use Data Lake Storage as *source* and *sink* data stores. If you don't have a storage account, see [Create an Azure storage account](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-account-create) for steps to create one. *Ensure the storage account allows access only from selected networks.* 

The file that we'll transform in this tutorial is moviesDB.csv, which can be found at this [GitHub content site](https://raw.githubusercontent.com/djpmsft/adf-ready-demo/master/moviesDB.csv). To retrieve the file from GitHub, copy the contents to a text editor of your choice to save it locally as a .csv file. To upload the file to your storage account, see [Upload blobs with the Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/storage-quickstart-blobs-portal). The examples will reference a container named **sample-data**.
