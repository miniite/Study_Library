---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/02_Install_the_Python_package"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a data factory and pipeline using Python - Install the Python package

[← Prerequisites](<01_Prerequisites.md>) · [Create a data factory client →](<03_Create_a_data_factory_client.md>) · section 2/8 of [Quickstart: Create a data factory and pipeline using Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Use a data factory to copy data from one location in Azure Blob storage to another location.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Open a terminal or command prompt with administrator privileges. 
2. First, install the Python package for Azure management resources:

    ```python
    pip install azure-mgmt-resource
    ```
3. To install the Python package for Data Factory, run the following command:

    ```python
    pip install azure-mgmt-datafactory
    ```

    The [Python SDK for Data Factory](https://github.com/Azure/azure-sdk-for-python) supports Python 2.7 and 3.6+.

4. To install the Python package for Azure Identity authentication, run the following command:

    ```python
    pip install azure-identity
    ```
    > **Note**
    > The "azure-identity" package might have conflicts with "azure-cli" on some common dependencies. If you meet any authentication issue, remove "azure-cli" and its dependencies, or use a clean machine without installing "azure-cli" package to make it work.
    > For Sovereign clouds, you must use the appropriate cloud-specific constants.  Please refer to [Connect to all regions using Azure libraries for Python Multi-cloud | Microsoft Docs for instructions to connect with Python in Sovereign clouds.](https://learn.microsoft.com/en-us/azure/developer/python/sdk/azure-sdk-sovereign-domain)
