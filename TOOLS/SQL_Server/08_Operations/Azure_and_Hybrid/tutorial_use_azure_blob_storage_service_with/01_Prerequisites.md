---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - Prerequisites

[← overview](<_index.md>) · [1 - Create stored access policy and shared access storage →](<02_1_Create_stored_access_policy_and.md>) · section 1/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must be familiar with SQL Server backup and restore concepts and T-SQL syntax.

To use this tutorial, you need an Azure storage account, SQL Server Management Studio (SSMS), access to an instance of SQL Server on-premises, access to an Azure virtual machine (VM) running an instance of SQL Server 2016 (13.x) or later version, and an `AdventureWorks2025` database. Additionally, the account used to issue the `BACKUP` and `RESTORE` commands should be in the **db_backupoperator** database role with **alter any credential** permissions.

- Get a free [Azure Account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- Create an [Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-quickstart-create-account?tabs=portal).
- Install [SQL Server 2017 Developer Edition](https://www.microsoft.com/sql-server/sql-server-downloads).
- Provision an [Azure VM running SQL Server](https://azure.microsoft.com/services/virtual-machines/sql-server/).
- Install [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/install/install).
- Download [AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure).
- Assign the user account to the role of [db_backupoperator](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles) and grant [alter any credential](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-credential-transact-sql) permissions.

> **Important**
> SQL Server doesn't support [Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction). Ensure that [hierarchical namespace](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace) isn't enabled on the storage account used for this tutorial.
