---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_installation/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install PolyBase on Windows - Prerequisites

[← overview](<_index.md>) · [Single node or PolyBase scale-out group →](<02_Single_node_or_PolyBase_scale_out.md>) · section 1/5 of [Install PolyBase on Windows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn to install PolyBase as a single node or PolyBase scale-out group. You can use an installation wizard or a command prompt. Finally, enable PolyBase.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-installation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- 64-bit SQL Server Evaluation edition.

- Microsoft .NET Framework 4.5.

- Minimum memory: 4 GB.

- Minimum hard-disk space: 2 GB.

- Recommended: Minimum of 16 GB RAM.

- PolyBase services require SQL Server service to have TCP/IP network protocol enabled to function correctly. TCP/IP is enabled by default on all editions of SQL Server except for the Developer and Express SQL Server editions. For PolyBase to function correctly on the Developer and Express editions, you must enable TCP/IP connectivity. See [Enable or disable a server network protocol](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/enable-or-disable-a-server-network-protocol). Additionally, if TCP/IP Protocol configuration setting **Listen All** is set to **No**, you must still have an entry for the correct listener port in either **TCP Dynamic Ports** or **TCP Ports** under **IPAll** in TCP/IP Properties. This is required due to the way PolyBase services resolve the listener port of the SQL Server Engine.

- PolyBase services require Shared Memory protocol to be enabled to function properly.

- PolyBase can be installed on only one SQL Server instance per machine.

- PolyBase installation doesn't support using `NT AUTHORITY\SYSTEM` as the service account.

- You can't add features to a failover cluster instance after creation. For example, you can't add the PolyBase feature to an existing failover cluster instance.
