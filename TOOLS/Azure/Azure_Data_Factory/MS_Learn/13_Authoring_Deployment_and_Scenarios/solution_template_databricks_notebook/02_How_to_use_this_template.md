---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/solution_template_databricks_notebook/02_How_to_use_this_template"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/solution-template-databricks-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transformation with Azure Databricks - How to use this template

[← Prerequisites + Import a notebook for Transformation](<01_Prerequisites_Import_a_notebook_fo.md>) · [Pipeline introduction and configuration →](<03_Pipeline_introduction_and_configur.md>) · section 2/3 of [Transformation with Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use a solution template to transform data by using a Databricks notebook in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/solution-template-databricks-notebook](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-databricks-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Go to the **Transformation with Azure Databricks** template and create new linked services for following connections.

   ![Connections setting](<../../_media/connections_preview_79a566.png>)

    - **Source Blob Connection** - to access the source data.

       For this exercise, you can use the public blob storage that contains the source files. Reference the following screenshot for the configuration. Use the following **SAS URL** to connect to source storage (read-only access):

       `https://storagewithdata.blob.core.windows.net/data?sv=2018-03-28&si=read%20and%20list&sr=c&sig=PuyyS6%2FKdB2JxcZN0kPlmHSBlD8uIKyzhBWmWzznkBw%3D`

        ![Selections for authentication method and SAS URL](<../../_media/source_blob_connection_bd15bd.png>)

    - **Destination Blob Connection** - to store the copied data.

       In the **New linked service** window, select your sink storage blob.

       ![Sink storage blob as a new linked service](<../../_media/destination_blob_connection_5b4bc1.png>)

    - **Azure Databricks** - to connect to the Databricks cluster.

        Create a Databricks-linked service by using the access key that you generated previously. You can opt to select an *interactive cluster* if you have one. This example uses the **New job cluster** option.

        ![Selections for connecting to the cluster](<../../_media/databricks_connection_a3ffbf.png>)

1. Select **Use this template**. You'll see a pipeline created.

    ![Create a pipeline](<../../_media/new_pipeline_538c82.png>)
