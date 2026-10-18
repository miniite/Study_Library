---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/sql_server_data_files_in_microsoft_azure/01_How_to_use_SQL_Server_data_files_i"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server data files in Microsoft Azure - How to use SQL Server data files in Azure - Quick start

[← overview](<_index.md>) · [Why use SQL Server data files in Microsoft Azure? →](<02_Why_use_SQL_Server_data_files_in_M.md>) · section 1/5 of [SQL Server data files in Microsoft Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Discover concepts and considerations that are central to storing SQL Server data files in Microsoft Azure Storage and some advantages of using Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/databases/sql-server-data-files-in-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ready to get started? Follow this step-by-step workflow to use SQL Server data files with Azure Blob storage:

### Prerequisites checklist

- [ ] SQL Server 2016 or later (on-premises or Azure VM)
- [ ] Azure subscription and storage account
- [ ] SQL Server Management Studio (SSMS)
- [ ] Understanding of T-SQL backup/restore concepts

### Implementation workflow

1. **Set up Azure storage** - Create storage account, container, and access policies
2. **Configure SQL Server credentials** - Create credentials with shared access signatures
3. **Create or migrate databases** - Use Azure blob URLs for database file locations
4. **Test and validate** - Verify database operations work correctly

### Get hands-on experience

**New to this feature?** Start with our comprehensive tutorial:

> **Tip**
> **[Tutorial: Use Azure Blob Storage with SQL Server databases](<../tutorial_use_azure_blob_storage_service_with/_index.md>)**
>
> This tutorial walks you through the complete process with real examples, including:
> - Setting up Azure storage with PowerShell
> - Creating SQL Server credentials
> - Backing up and restoring databases
> - Working with file-snapshot backups

For quick reference, see the [SQL Server concepts](#sql-server-concepts) section below for code examples.
