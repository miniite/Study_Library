---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/create_in_memory_oltp_app_control_managed_ins/02_How_does_a_managed_installer_work"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to create In-Memory OLTP App Control and managed installer policies - How does a managed installer work?

[← What is HkDllGen?](<01_What_is_HkDllGen.md>) · [Enable the Hekaton DLL generator →](<03_Enable_the_Hekaton_DLL_generator.md>) · section 2/8 of [How to create In-Memory OLTP App Control and managed installer policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to create Windows Defender Application Control policies and designate the hkdllgen.exe (Hekaton DLL generator) as a managed installer for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A managed installer uses a special rule collection in [AppLocker](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview#AppLocker) to designate binaries that your organization trusts as an authorized source for application installation. When one of these trusted binaries runs, Windows monitors the binary's process (and any child processes it launches) and watches for files being written to disk. As files are written, a claim or tag is added to the file as originating from a managed installer.

The origin claim is a kernel-managed extended attribute. It isn't an Authenticode signature and doesn't change the generated DLL's publisher or signing status.

By using AppLocker, App Control for Business (formerly Windows Defender Application Control, or WDAC) can be configured to trust files that a managed installer installs by adding the **Enabled:Managed Installer** option to an App Control policy. When you set that option, App Control checks for managed installer origin information when determining whether to allow a binary to run. As long as there are no deny rules for the binary, App Control allows it to run based purely on its managed installer origin. AppLocker also controls the execution of executable files that it designates as a managed installer, but it doesn't offer a chain of trust for executables and DLLs like WDAC. This article walks through how to designate and configure the HkDllGen process as a managed installer that both AppLocker and WDAC can use.
