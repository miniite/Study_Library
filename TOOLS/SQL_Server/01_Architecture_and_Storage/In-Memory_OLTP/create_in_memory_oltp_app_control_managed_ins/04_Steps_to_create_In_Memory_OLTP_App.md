---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/create_in_memory_oltp_app_control_managed_ins/04_Steps_to_create_In_Memory_OLTP_App"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to create In-Memory OLTP App Control and managed installer policies - Steps to create In-Memory OLTP AppLocker and managed installer policies

[← Enable the Hekaton DLL generator](<03_Enable_the_Hekaton_DLL_generator.md>) · [Enable the managed installer option in the Windows Defender Application Control for Business Wizard →](<05_Enable_the_managed_installer_optio.md>) · section 4/8 of [How to create In-Memory OLTP App Control and managed installer policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to create Windows Defender Application Control policies and designate the hkdllgen.exe (Hekaton DLL generator) as a managed installer for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/create-in-memory-oltp-app-control-managed-installer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can't use the AppLocker policy creation UI in GPO Editor (`gpedit.msc`) or the AppLocker PowerShell cmdlets to create rules for the managed installer rule collection. However, you can use an XML or text editor to convert an EXE rule collection policy into a managed installer rule collection.

> **Important**
> You need an AppLocker policy before you add the Hekaton DLL generation executable to a server's AppLocker Control policy configuration. Without a policy, Windows Defender might block basic operating system functions. For more information about creating, testing, and maintaining application control policies, see the [AppLocker deployment guide](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-policies-deployment-guide).

The remaining examples in this article apply to **Windows Server 2022** and **Windows 11** and later versions.

To verify that at least an *exe* rule collection exists within the server's AppLocker Control policy configuration, run the following PowerShell command:

```powershell
Get-AppLockerPolicy -Effective
```

Or, run the following command to save the output of the effective policies to an XML file for viewing:

```powershell
Get-AppLockerPolicy -Effective -Xml > effective_app_policy.xml
```

The following steps walk through the process of creating and applying a policy that you can apply to a local server. A managed installer policy that is generated using these steps can be merged into a GPO-wide policy and distributed to all SQL Server instances within an environment, or applied to a single server's local policy. You should work with a domain administrator to apply the Code Integrity policy from the domain level.

1. Use [New-AppLockerPolicy](https://learn.microsoft.com/en-us/powershell/module/applocker/new-applockerpolicy) to make an EXE rule for the file you're designating as a managed installer. This example creates a rule for Hekaton DLL generator by using the Publisher rule type, but you can use any AppLocker rule type. You might need to reformat the output for readability.

   ```powershell
   # Change the current working path of the PowerShell command line or ISE to
   # something other than the default (that is, C:\Temp). Retrieve SQL Server Path.
   $sqlPathParams = @{
      Path = 'HKLM:\SOFTWARE\Microsoft\MSSQLServer\Setup'
      Name = 'SQLPath'
   }
   $SQLPath = Get-ItemProperty @sqlPathParams

   $joinPathParams = @{
      Path = $SQLPath.SQLPath
      ChildPath = 'Binn\xtp'
   }
   $FullPath = Join-Path @joinPathParams

   # Set an environment variable for the In-memory OLTP Path.
   [System.Environment]::SetEnvironmentVariable('SQLPathWithXtp', $FullPath, 'Process')

   # Generate an AppLocker Policy for hkdllgen.exe in the current working directory.
   # The Get-AppLockerFileInformation cmdlet extracts the executable's publisher
   # information, and generates a hash for the binary.
   $hkDllGenPath = Join-Path -Path $env:SQLPathWithXtp -ChildPath 'hkdllgen.exe'

   $newPolicyParams = @{
      RuleType = 'Publisher'
      User = 'Everyone'
      Xml = $true
   }
   Get-ChildItem -Path $hkDllGenPath |
   Get-AppLockerFileInformation |
   New-AppLockerPolicy @newPolicyParams > AppLocker_HkDllGen_Policy.xml
   ```

1. Manually edit the `AppLocker_HkDllGen_Policy.xml` and change the following attribute values:

   - `RuleCollection Type` to `ManagedInstaller`
   - `EnforcementMode` to `AuditOnly`
   - `BinaryVersionRange LowSection` to `"*"` and `HighSection` to `"*"`

   Change:

   ```xml
   <RuleCollection Type="Exe" EnforcementMode="NotConfigured">
   ```

   to:

   ```xml
   <RuleCollection Type="ManagedInstaller" EnforcementMode="AuditOnly">
   ```

   Change:

   ```xml
   <BinaryVersionRange LowSection="2022.160.4175.1" HighSection="2022.160.4175.1"/>
   ```

   to:

   ```xml
   <BinaryVersionRange LowSection="*" HighSection="*"/>
   ```

1. Deploy the AppLocker managed installer configuration policy. You can either import the AppLocker policy and deploy it with Group Policy, or use a script to deploy the policy with the `Set-AppLockerPolicy` cmdlet as shown in the following PowerShell command.

   ```powershell
   #Enable the AppLocker Policy and merge with the existing policy that exists on the system.
   Set-AppLockerPolicy -XmlPolicy .\AppLocker_HkDllGen_Policy.xml -Merge -ErrorAction SilentlyContinue
   ```

1. If you deploy the AppLocker policy with a PowerShell script, use the `appidtel.exe` utility from an Administrative command prompt to configure the AppLocker Application Identity service and AppLocker filter driver.

   ```cmd
   appidtel.exe start [-mionly]
   ```
