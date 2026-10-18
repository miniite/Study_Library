---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/create_in_memory_oltp_app_control_managed_ins/07_Verify_that_the_Hekaton_DLLs_gener"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to create In-Memory OLTP App Control and managed installer policies - Verify that the Hekaton DLLs generated are trusted by Code Integrity

[← Manually deploy a Code Integrity policy](<06_Manually_deploy_a_Code_Integrity_p.md>) · [Related content →](<08_Related_content.md>) · section 7/8 of [How to create In-Memory OLTP App Control and managed installer policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to create Windows Defender Application Control policies and designate the hkdllgen.exe (Hekaton DLL generator) as a managed installer for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the AppLocker Managed Installer rule and required AppLocker services are active, generate a new In-Memory OLTP DLL through HkDllGen. Windows tracks the HkDllGen process tree and adds a [`$KERNEL.SMARTLOCKER.ORIGINCLAIM`](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/operations/configure-appcontrol-managed-installer#using-fsutil-to-query-extended-attributes-for-managed-installer-mi) extended attribute to files created by that process tree.

When App Control is operating in audit or enforcement mode with **Enabled:Managed Installer**, Code Integrity can trust the generated DLL based on its managed installer origin. To verify that the extended attribute was added, select a newly generated DLL from the `\Data\xtp\<database_id>` folder and run the following command from an elevated command prompt:

```console
fsutil file queryea "D:\SQL\MSSQL17.MSSQLSERVER\MSSQL\DATA\xtp\5\xtp_t_5_64719283_196202718557591_1.dll"
```

![Screenshot of fsutil output.](<../../../_media/8_fsutil_verification_a25a1b.png>)

The presence of `$KERNEL.SMARTLOCKER.ORIGINCLAIM` alone doesn't confirm that the file has a managed installer origin. The same extended attribute can record Intelligent Security Graph origin and how trust was inherited. In the first data row, `00` at the start of the second `ULONG` identifies Managed Installer origin, while `01` identifies Intelligent Security Graph origin. To evaluate the remaining origin-claim values, see the [Managed Installer and ISG technical reference](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/operations/configure-appcontrol-managed-installer#using-fsutil-to-query-extended-attributes-for-managed-installer-mi).

## Remove Managed Installer feature

To remove the Managed Installer feature from the device, remove the Managed Installer AppLocker policy from the device by following the instructions in [Delete an AppLocker rule: Clear AppLocker policies on a single system or remote systems](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/delete-an-applocker-rule#to-clear-applocker-policies-on-a-single-system-or-remote-systems).
