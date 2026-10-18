---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_installation/05_Post_installation_notes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Windows - Post-installation notes

[← Use a command prompt](<04_Use_a_command_prompt.md>) · [overview ↑](<_index.md>) · section 5/5 of [Install PolyBase on Windows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn to install PolyBase as a single node or PolyBase scale-out group. You can use an installation wizard or a command prompt. Finally, enable PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

PolyBase installs three user databases: `DWConfiguration`, `DWDiagnostics`, and `DWQueue`. These databases are for PolyBase use. Don't alter or delete them.

### Avoid split version

Adding PolyBase to an existing installation of SQL Server on Windows will install the feature at the version level of the installation media, which might be behind the version level other features of SQL Server. This might result in unexpected behavior or errors. Always follow up installing the PolyBase feature by bringing the new feature up to the same version level. Install service packs (SPs), cumulative updates (CUs), and/or general distribution releases (GDRs) as needed. To determine the version of PolyBase, see [Determine the version, edition, and update level of SQL Server and its components](https://learn.microsoft.com/en-us/troubleshoot/sql/general/determine-version-edition-update-level#polybase).

This split-version scenario isn't possible when adding the feature to SQL Server on Linux.

<a id="confirminstall"></a>

### How to confirm installation

Run the following command. If PolyBase is installed, the return is `1`. Otherwise, it's `0`.

```sql
SELECT SERVERPROPERTY ('IsPolyBaseInstalled') AS IsPolyBaseInstalled;
```

### Firewall rules

SQL Server PolyBase setup creates the following firewall rules on the machine:

- SQL Server PolyBase - Database Engine - \<SQLServerInstanceName> (TCP-In)

- SQL Server PolyBase - PolyBase Services - \<SQLServerInstanceName> (TCP-In)

- SQL Server PolyBase - SQL Browser - (UDP-In)

At installation, if you use the SQL Server instance as part of a PolyBase scale-out group, these rules are enabled. The firewall opens to allow incoming connections. They're allowed for the SQL Server Database Engine, SQL Server PolyBase Engine, SQL Server PolyBase Data Movement service, and the SQL browser. If the firewall service on the machine isn't running during installation, SQL Server setup fails to enable these rules. In that case, start the firewall service on the machine and enable these rules post-installation.

#### Enable the firewall rules

1. Open **Control Panel**.

1. Select **System and Security**, and select **Windows Firewall**.

1. Select **Advanced Settings**, and select **Inbound rules**.

1. Right-click the disabled rule, and then select **Enable rule**.

### PolyBase service accounts

To change the service accounts for the PolyBase Engine and PolyBase Data Movement service, uninstall and reinstall the PolyBase feature. If the password for the service account was changed in Active Directory, you can change the service account password with Windows Services Console (services.msc).

## Related content

- [PolyBase configuration and security for Hadoop](<../polybase_configuration.md>)
- [Big data options on the Microsoft SQL Server platform](https://learn.microsoft.com/en-us/sql/big-data-cluster/big-data-options)
