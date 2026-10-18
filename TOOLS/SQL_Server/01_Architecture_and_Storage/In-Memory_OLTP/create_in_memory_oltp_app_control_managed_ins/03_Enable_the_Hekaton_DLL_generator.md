---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/create_in_memory_oltp_app_control_managed_ins/03_Enable_the_Hekaton_DLL_generator"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to create In-Memory OLTP App Control and managed installer policies - Enable the Hekaton DLL generator

[← How does a managed installer work?](<02_How_does_a_managed_installer_work.md>) · [Steps to create In-Memory OLTP AppLocker and managed installer policies →](<04_Steps_to_create_In_Memory_OLTP_App.md>) · section 3/8 of [How to create In-Memory OLTP App Control and managed installer policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to create Windows Defender Application Control policies and designate the hkdllgen.exe (Hekaton DLL generator) as a managed installer for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Example

This example enables the Hekaton DLL generator by using `sp_configure` with the `external xtp dll gen util enabled` option. Create a test database and a test memory-optimized table.

1. Create a test database.

   ```sql
   USE master;
   GO

   EXECUTE sp_configure 'external xtp dll gen util enabled', 1;
   RECONFIGURE;
   GO

   CREATE DATABASE HekatonDbForTesting ON
   PRIMARY (
       NAME = N'HekatonDbForTesting_Data',
       FILENAME = N'<path-to-data-directory>\HekatonDbForTesting_Data.mdf'
   ),
   FILEGROUP [HekatonDbForTestin_XTP_FG] CONTAINS MEMORY_OPTIMIZED_DATA (
       NAME = HekatonDbForTesting_XTP_CHKPOINT,
       FILENAME = N'<path-to-data-directory>\HekatonDbForTesting_XTP_CHKPOINT'
   )
   LOG ON (
       NAME = N'HekatonDbForTesting_log',
       FILENAME = N'<Path_To_Log_Directory>\HekatonDbForTesting_Log.ldf'
   );
   GO
   ```

1. Create a test table within the test database.

   ```sql
   USE HekatonDbForTesting;
   GO

   CREATE TABLE dbo.TestCustomerTable
   (
       CustomerId INT NOT NULL
           PRIMARY KEY NONCLUSTERED HASH WITH (BUCKET_COUNT = 1000000),
       FirstName NVARCHAR (50) NOT NULL,
       LastName NVARCHAR (50) NOT NULL
   )
   WITH (MEMORY_OPTIMIZED = ON, DURABILITY = SCHEMA_AND_DATA);
   GO
   ```

1. A `.gen` file is created alongside each DLL generated through HkDllGen in the `<path-to-data-directory>\xtp\<database_id>` subdirectory. This file captures HkDllGen output and is normally zero length after a successful compilation. Its presence indicates that the external generator was invoked. The generated DLLs aren't Authenticode-signed. For Windows to trust the generated DLLs based on their origin, you need Managed Installer tracking and an App Control policy.

Existing DLLs don't gain managed installer origin information retroactively. Generate a new DLL after managed installer tracking is active when validating the policy.
