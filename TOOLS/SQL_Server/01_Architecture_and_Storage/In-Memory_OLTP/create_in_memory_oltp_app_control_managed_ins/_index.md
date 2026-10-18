---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/create_in_memory_oltp_app_control_managed_ins"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to create In-Memory OLTP App Control and managed installer policies

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create Windows Defender Application Control policies and designate the hkdllgen.exe (Hekaton DLL generator) as a managed installer for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

SQL Server compiles and links a dynamic-link library (DLL) for every natively compiled table and stored procedure, containing the native implementation of those objects in C code. While In-Memory OLTP DLLs are generated dynamically, the files can present challenges in environments where code integrity enforcement is required.

## Sections (read in order)

1. [What is HkDllGen?](<01_What_is_HkDllGen.md>)
2. [How does a managed installer work?](<02_How_does_a_managed_installer_work.md>)
3. [Enable the Hekaton DLL generator](<03_Enable_the_Hekaton_DLL_generator.md>)
4. [Steps to create In-Memory OLTP AppLocker and managed installer policies](<04_Steps_to_create_In_Memory_OLTP_App.md>)
5. [Enable the managed installer option in the Windows Defender Application Control for Business Wizard](<05_Enable_the_managed_installer_optio.md>)
6. [Manually deploy a Code Integrity policy](<06_Manually_deploy_a_Code_Integrity_p.md>)
7. [Verify that the Hekaton DLLs generated are trusted by Code Integrity](<07_Verify_that_the_Hekaton_DLLs_gener.md>)
8. [Related content](<08_Related_content.md>)
