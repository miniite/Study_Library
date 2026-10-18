---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/create_in_memory_oltp_app_control_managed_ins/01_What_is_HkDllGen"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to create In-Memory OLTP App Control and managed installer policies - What is HkDllGen?

[← overview](<_index.md>) · [How does a managed installer work? →](<02_How_does_a_managed_installer_work.md>) · section 1/8 of [How to create In-Memory OLTP App Control and managed installer policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to create Windows Defender Application Control policies and designate the hkdllgen.exe (Hekaton DLL generator) as a managed installer for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In SQL Server 2022 (16.x) Cumulative Update 17 and later versions, the In-Memory OLTP feature includes the Hekaton DLL generator, or HkDllGen. Without HkDllGen, SQL Server generates C source inside `sqlservr.exe` and launches the compiler, which invokes the linker to create the In-Memory OLTP DLL. With external generation enabled, SQL Server exports serialized object metadata and launches the Microsoft-signed `hkdllgen.exe`. HkDllGen validates and imports that metadata, generates the C source in its own process, and launches the compiler and linker.

To enforce code integrity for these DLLs, use AppLocker to designate the Microsoft-signed `hkdllgen.exe` as a managed installer and enable Managed Installer trust in the [App Control for Business policy, formerly Windows Defender Application Control (WDAC)](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview). Windows then records that the generated DLLs came from the HkDllGen process tree, allowing App Control to trust them based on their managed installer origin.

HkDllGen is the first step toward meeting regulatory requirements that include [code integrity](https://learn.microsoft.com/en-us/azure/security/fundamentals/code-integrity#code-integrity-as-an-authorization-gate) for In-Memory OLTP. In this scenario, code integrity ensures that Windows can establish a trusted origin for each generated DLL and evaluate that trust when SQL Server loads it. The generated DLL isn't Authenticode-signed. Windows trusts it based on how it was created.
