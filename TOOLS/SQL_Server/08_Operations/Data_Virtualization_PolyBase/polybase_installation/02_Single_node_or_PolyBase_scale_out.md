---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_installation/02_Single_node_or_PolyBase_scale_out"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Windows - Single node or PolyBase scale-out group

[← Prerequisites](<01_Prerequisites.md>) · [Use the installation wizard →](<03_Use_the_installation_wizard.md>) · section 2/5 of [Install PolyBase on Windows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn to install PolyBase as a single node or PolyBase scale-out group. You can use an installation wizard or a command prompt. Finally, enable PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you install PolyBase on your SQL Server instances, decide whether you want a single node installation or a [PolyBase scale-out group](<../polybase_scale_out_groups.md>).

Scale-out group functionality is retired and removed from the product in SQL Server 2022 (16.x). PolyBase data virtualization will continue to be fully supported as a scale-up feature in SQL Server. For more information, see [Big data options on the Microsoft SQL Server platform](https://learn.microsoft.com/en-us/sql/big-data-cluster/big-data-options).

For the PolyBase service account, choose:
- the default virtual service account (VSA) for stand-alone installations of PolyBase.
- a domain account, with a group managed service account (gMSA) preferred, for installations in a PolyBase scale-out group. For more information, see [Group Managed Service Accounts Overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview).

For a PolyBase scale-out group in SQL Server 2016 (13.x) - SQL Server 2019 (15.x), make sure that:

- All the machines are on the same domain.
- You use the same domain service account and password during PolyBase installation.
- Your SQL Server instances can communicate with one another over the network.
- The SQL Server instances are all the same version of SQL Server.

After installation of PolyBase to either standalone or in a scale-out group, you can't change to a scale-out group or standalone service. If you need to change an existing installation of PolyBase to a standalone instance or a scale-out group, uninstall and reinstall the PolyBase feature.
