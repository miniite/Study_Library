---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_installation/04_Use_a_command_prompt"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Windows - Use a command prompt

[← Use the installation wizard](<03_Use_the_installation_wizard.md>) · [Post-installation notes →](<05_Post_installation_notes.md>) · section 4/5 of [Install PolyBase on Windows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn to install PolyBase as a single node or PolyBase scale-out group. You can use an installation wizard or a command prompt. Finally, enable PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the values in this table to create installation scripts. The SQL Server PolyBase Engine and SQL Server PolyBase Data Movement service must run under the same account. In a PolyBase scale-out group, PolyBase services on all nodes must run under the same domain account.

| SQL Server component | Parameter and values | Description |
| --- | --- | --- |
| SQL Server setup control | **Required**<br /><br />/FEATURES=PolyBase | Selects PolyBase feature. |
| SQL Server PolyBase Engine | **Optional**<br /><br />/PBENGSVCACCOUNT | Specifies the account for the engine service. The default is **NT Authority\NETWORK SERVICE**. |
| SQL Server PolyBase Engine | **Optional**<br /><br />/PBENGSVCPASSWORD | Specifies the password for the engine service account. |
| SQL Server PolyBase Engine | **Optional**<br /><br />/PBENGSVCSTARTUPTYPE | Specifies the startup mode for the PolyBase Engine: Automatic (default), Disabled, and Manual. |
| SQL Server PolyBase Data Movement | **Optional**<br /><br />/PBDMSSVCACCOUNT | Specifies the account for the data movement service. The default is **NT Authority\NETWORK SERVICE**. |
| SQL Server PolyBase Data Movement | **Optional**<br /><br />/PBDMSSVCPASSWORD | Specifies the password for the data movement account. |
| SQL Server PolyBase Data Movement | **Optional**<br /><br />/PBDMSSVCSTARTUPTYPE | Specifies the startup mode for the data movement service: Automatic (default), Disabled, and Manual. |
| PolyBase | **Optional**<br /><br />/PBSCALEOUT | Specifies whether the SQL Server instance is used as a part of a PolyBase scale-out computational group.<br />Supported values: True, False. |
| PolyBase | **Optional**<br /><br />/PBPORTRANGE | Specifies a port range with at least six ports for PolyBase services. Example:<br />`/PBPORTRANGE=16450-16460` |

| SQL Server component | Parameter and values | Description |
| --- | --- | --- |
| SQL Server setup control | **Required**<br /><br />/FEATURES=PolyBaseCore, PolyBaseJava, PolyBase | PolyBaseCore installs support for all PolyBase features except Hadoop connectivity. PolyBaseJava enables Hadoop connectivity. PolyBase installs both. |
| SQL Server PolyBase Engine | **Optional**<br /><br />/PBENGSVCACCOUNT | Specifies the account for the engine service. The default is **NT Authority\NETWORK SERVICE**. |
| SQL Server PolyBase Engine | **Optional**<br /><br />/PBENGSVCPASSWORD | Specifies the password for the engine service account. |
| SQL Server PolyBase Engine | **Optional**<br /><br />/PBENGSVCSTARTUPTYPE | Specifies the startup mode for the PolyBase Engine: Automatic (default), Disabled, and Manual. |
| SQL Server PolyBase Data Movement | **Optional**<br /><br />/PBDMSSVCACCOUNT | Specifies the account for data movement service. The default is **NT Authority\NETWORK SERVICE**. |
| SQL Server PolyBase Data Movement | **Optional**<br /><br />/PBDMSSVCPASSWORD | Specifies the password for the data movement account. |
| SQL Server PolyBase Data Movement | **Optional**<br /><br />/PBDMSSVCSTARTUPTYPE | Specifies the startup mode for the data movement service: Automatic (default), Disabled, and Manual. |
| PolyBase | **Optional**<br /><br />/PBSCALEOUT | Specifies whether the SQL Server instance is used as a part of a PolyBase scale-out computational group.<br />Supported values: True, False. |
| PolyBase | **Optional**<br /><br />/PBPORTRANGE | Specifies a port range with at least six ports for PolyBase services. Example:<br />`/PBPORTRANGE=16450-16460` |

After installation, you must [enable the PolyBase feature](#enable).

**Example**

This example shows a sample setup script. Replace each `<password>` occurrence with a strong password.

```cmd
Setup.exe /Q /ACTION=INSTALL /IACCEPTSQLSERVERLICENSETERMS /FEATURES=SQLEngine,PolyBase
/INSTANCENAME=MSSQLSERVER /SQLSYSADMINACCOUNTS="\<fabric-domain>\Administrator"
/INSTANCEDIR="C:\Program Files\Microsoft SQL Server" /PBSCALEOUT=TRUE
/PBPORTRANGE=16450-16460 /SECURITYMODE=SQL /SAPWD="<password>"
/PBENGSVCACCOUNT="<DomainName>\<UserName>" /PBENGSVCPASSWORD="<password>"
/PBDMSSVCACCOUNT="<DomainName>\<UserName>" /PBDMSSVCPASSWORD="<password>"
```

For SQL Server 2022 (16.x) and later versions, read the Microsoft SQL Server Software License Terms at [aka.ms/useterms](https://aka.ms/useterms).

<a id="enable"></a>

## Enable PolyBase

After installation, PolyBase must be enabled to access its features. Use the following Transact-SQL command. SQL Server 2019 instances deployed during Big Data Cluster installation have this setting enabled by default. The `polybase enabled` configuration option was introduced in SQL Server 2019 (15.x).

```sql
exec sp_configure @configname = 'polybase enabled', @configvalue = 1;
RECONFIGURE;
```
