---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/solution_templates_introduction"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/solution-templates-introduction"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Templates

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/solution-templates-introduction)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use a pre-defined template to get started quickly with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/solution-templates-introduction](https://learn.microsoft.com/en-us/azure/data-factory/solution-templates-introduction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Templates are predefined Azure Data Factory pipelines that allow you to get started quickly with Data Factory. Templates are useful when you're new to Data Factory and want to get started quickly. These templates reduce the development time for building data integration projects thereby improving developer productivity.

## Create Data Factory pipelines from templates

You can get started creating a Data Factory pipeline from a template in the following two ways:

1.  Select **Pipeline templates** in the **Discover more** section of the Data Factory home page to open the template gallery.

    ![Screenshot showing how to open the template gallery from the Data Factory home page.](<../_media/home_page_pipeline_templates_tile_d312d6.png>)

1.  On the Author tab in Resource Explorer, select **+**, then select **Pipeline from template** to open the template gallery.

    ![Screenshot showing how to open the template gallery from the Author tab.](<../_media/templates_introduction_image_2_6b7317.png>)

## Template Gallery

![Screenshot showing the Template gallery page.](<../_media/templates_introduction_image_3_90d27e.png>)

### Out of the box Data Factory templates

Data Factory uses Azure Resource Manager templates for saving data factory pipeline templates. You can see all the Resource Manager templates, along with the manifest file used for out of the box Data Factory templates, in the [official Azure Data Factory GitHub repo](https://github.com/Azure/Azure-DataFactory/tree/master/templates). The predefined templates provided by Microsoft include but are not limited to the following items:

-   Copy templates:

    -   [Bulk copy from Database](<solution_template_bulk_copy_with_control_tabl.md>)
    
    -   [Copy new files by LastModifiedDate](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-copy-new-files-lastmodifieddate)

    -   [Copy multiple file containers between file-based stores](<solution_template_copy_files_multiple_contain.md>)

    -   [Move files](<solution_template_move_files.md>)

    -   [Delta copy from Database](<solution_template_delta_copy_with_control_tab/_index.md>)

    -   Copy from \<source\> to \<destination\>

        -   [From Amazon S3 to Azure Data Lake Store Gen 2](<solution_template_migration_s3_azure/_index.md>)

        -   From Google Big Query to Azure Data Lake Store Gen 2

        -   From HDF to Azure Data Lake Store Gen 2

        -   From Netezza to Azure Data Lake Store Gen 1

        -   From SQL Server on premises to Azure SQL Database

        -   From SQL Server on premises to Azure Synapse Analytics

        -   From Oracle on premises to Azure Synapse Analytics

-   SSIS templates

    -   Schedule Azure-SSIS Integration Runtime to execute SSIS packages

-   Transform templates

    -   [ETL with Azure Databricks](<solution_template_databricks_notebook/_index.md>)

### My Templates

You can also save a pipeline as a template by selecting **Save as template** on the Pipeline tab.

![Screenshot showing how to save a pipeline as a template.](<../_media/templates_introduction_image_4_56b62e.png>)

After checking the **My templates** box in the **Template gallery** page, you can view pipelines saved as templates in the right pane of this page. 

![Screenshot showing the My templates pane.](<../_media/templates_introduction_image_5_2f6796.png>)

> **Note**
> To use the My Templates feature, you have to enable GIT integration. Both Azure DevOps GIT and GitHub are supported.

### Community Templates

Community members are now welcome to contribute to the Template Gallery. You will be able to see these templates when you filter by **Contributor**. 

![Screenshot of template gallery showing a Community contributor option under the Contributor filter.](<../_media/templates_introduction_image_6_ff0b77.png>)

To learn how you can contribute to the template gallery, please read our [introduction](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/introducing-azure-data-factory-community-templates/ba-p/3650989) and [instructions](https://github.com/Azure/Azure-DataFactory/tree/main/community%20templates). 

> **Note**
> Community template submissions will be reviewed by the Azure Data Factory team. If your submission, does not meet our guidelines or quality checks, we will not merge your template into the gallery.
