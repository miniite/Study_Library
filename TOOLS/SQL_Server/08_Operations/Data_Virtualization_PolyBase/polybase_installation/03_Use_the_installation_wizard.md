---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_installation/03_Use_the_installation_wizard"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Windows - Use the installation wizard

[← Single node or PolyBase scale-out group](<02_Single_node_or_PolyBase_scale_out.md>) · [Use a command prompt →](<04_Use_a_command_prompt.md>) · section 3/5 of [Install PolyBase on Windows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn to install PolyBase as a single node or PolyBase scale-out group. You can use an installation wizard or a command prompt. Finally, enable PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Run the SQL Server setup.exe.

1. Select **Installation**, and then select **New standalone SQL Server installation or add features**.

1. On the Feature Selection page, select **PolyBase Query Service for External Data**.

   > **Note**
   > With SQL Server 2019 (15.x) and later, PolyBase includes an additional option **Java connector for HDFS data sources**. See [SQL Server preview features](https://www.microsoft.com/sql-server/blog/2019/04/24/sql-server-2019-community-technology-preview-2-5-is-now-available) for more information about this feature.

1. On the Server Configuration page, configure the **SQL Server PolyBase Engine Service** and **SQL Server PolyBase Data Movement Service** to run under the same domain account.

   In a PolyBase scale-out group, the PolyBase Engine and PolyBase Data Movement service on all nodes must run under the same domain account. See [PolyBase scale-out groups](#single-node-or-polybase-scale-out-group).

1. On the PolyBase Configuration page, select one of the two options. For more information, see [PolyBase scale-out groups](<../polybase_scale_out_groups.md>).

   - Use the SQL Server instance as a standalone PolyBase-enabled instance.

     Choose this option to use the SQL Server instance as a standalone head node.

   - Use the SQL Server instance as part of a PolyBase scale-out group. This option opens the firewall to allow incoming connections. Connections are allowed for the SQL Server Database Engine, SQL Server PolyBase Engine, SQL Server PolyBase Data Movement service, and the SQL browser. The firewall also allows incoming connections from other nodes in a PolyBase scale-out group.

     This option also enables Microsoft Distributed Transaction Coordinator (MSDTC) firewall connections and modifies MSDTC registry settings.

1. On the **PolyBase Configuration** page, specify a port range with at least six ports. SQL Setup allocates the first six available ports from the range.

   > **Important**
   > Only in SQL Server 2019 (15.x), after installation, you must [enable the PolyBase feature](#enable).

<a id="installing"></a>
