---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal_private/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data securely from Azure Blob storage to a SQL database by using private endpoints - Prerequisites

[← overview](<_index.md>) · [Create a data factory →](<02_Create_a_data_factory.md>) · section 1/4 of [Copy data securely from Azure Blob storage to a SQL database by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This tutorial provides step-by-step instructions for using the Azure portal to create a data factory with a pipeline. The pipeline uses the copy activity to copy data from Azure Blob storage to an Azure SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* **Azure subscription**. If you don't have an Azure subscription, create a [free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* **Azure storage account**. You use Blob storage as a *source* data store. If you don't have a storage account, see [Create an Azure storage account](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-account-create) for steps to create one. *Ensure the storage account allows access only from selected networks.* 
* **Azure SQL Database**. You use the database as a *sink* data store. If you don't have an Azure SQL database, see [Create a SQL database](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart) for steps to create one. *Ensure the SQL Database account allows access only from selected networks.* 

### Create a blob and a SQL table

Now, prepare your blob storage and SQL database for the tutorial by performing the following steps.

#### Create a source blob

1. Open Notepad. Copy the following text, and save it as an **emp.txt** file on your disk:

    ```
    FirstName,LastName
    John,Doe
    Jane,Doe
    ```

1. Create a container named **adftutorial** in your blob storage. Create a folder named **input** in this container. Then, upload the **emp.txt** file to the **input** folder. Use the Azure portal or tools such as [Azure Storage Explorer](https://storageexplorer.com/) to do these tasks.

#### Create a sink SQL table

Use the following SQL script to create the **dbo.emp** table in your SQL database:

```sql
CREATE TABLE dbo.emp
(
    ID int IDENTITY(1,1) NOT NULL,
    FirstName varchar(50),
    LastName varchar(50)
)
GO

CREATE CLUSTERED INDEX IX_emp_ID ON dbo.emp (ID);
```
