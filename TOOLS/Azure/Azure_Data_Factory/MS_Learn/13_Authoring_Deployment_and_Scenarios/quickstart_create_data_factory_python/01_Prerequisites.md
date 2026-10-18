---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a data factory and pipeline using Python - Prerequisites

[← overview](<_index.md>) · [Install the Python package →](<02_Install_the_Python_package.md>) · section 1/8 of [Quickstart: Create a data factory and pipeline using Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Use a data factory to copy data from one location in Azure Blob storage to another location.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* An Azure account with an active subscription. [Create one for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

* [Python 3.6+](https://www.python.org/downloads/).

* [An Azure Storage account](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-account-create).

* [Azure Storage Explorer](https://storageexplorer.com/) (optional).

* [An application in Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#register-an-application-with-azure-ad-and-create-a-service-principal). Create the application by following the steps in this link, using Authentication Option 2 (application secret), and assign the application to the  **Contributor** role by following instructions in the same article. Make note of the following values as shown in the article to use in later steps: **Application (client) ID, client secret value, and tenant ID.**

## Create and upload an input file

1. Launch Notepad. Copy the following text and save it as **input.txt** file on your disk.

    ```text
    John|Doe
    Jane|Doe
    ```
2.	Use tools such as [Azure Storage Explorer](https://storageexplorer.com/) to create the **adfv2tutorial** container, and **input** folder in the container. Then, upload the **input.txt** file to the **input** folder.
