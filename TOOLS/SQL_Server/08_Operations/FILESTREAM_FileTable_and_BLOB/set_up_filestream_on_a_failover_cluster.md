---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/set_up_filestream_on_a_failover_cluster"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/set-up-filestream-on-a-failover-cluster"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set Up FILESTREAM on a Failover Cluster

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/set-up-filestream-on-a-failover-cluster)

<!-- explainer:start -->
> **From Microsoft Learn** - Find out how to set up FILESTREAM on a failover cluster in SQL Server, and learn what to enable before you set it up.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/set-up-filestream-on-a-failover-cluster](https://learn.microsoft.com/en-us/sql/relational-databases/blob/set-up-filestream-on-a-failover-cluster); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This topic describes how to enable FILESTREAM on a failover cluster. Before you try this procedure, you should understand [failover clustering](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/windows/always-on-failover-cluster-instances-sql-server) and have FILESTREAM enabled. For information about how to enable FILESTREAM, see [Enable and Configure FILESTREAM](<enable_and_configure_filestream.md>).  
  
### To set up FILESTREAM on a failover cluster  
  
1.  Set up the primary node for the failover cluster.  
  
     After the setup finishes, enable FILESTREAM on the primary node by using **SQL Server Configuration Manager**. This enables the settings that require Windows Admin privileges. If remote access is required, select **Allow remote clients to have streaming access to FILESTREAM data**. This will create a file-share cluster resource.  
  
2.  Set up a passive node.  
  
     After the setup finishes, enable FILESTREAM on the passive node by using **SQL Server Configuration Manager**. The name that you specify for **Windows Share Name** must be the same across all nodes in the cluster.  
  
3.  To add more passive nodes, repeat step 2.  
  
4.  After all the nodes are added, complete the process by executing the sp_configure stored procedure on each instance of SQL Server.  
  
5.  To add and enable additional nodes to the cluster at any time, you can repeat steps 2, 3, and 4.  
  
## Related content

- [Server configuration options](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-configuration-options-sql-server)
- [Create a New Always On Failover Cluster Instance (Setup)](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/install/create-a-new-sql-server-failover-cluster-setup)
- [Remove a failover cluster instance (Setup)](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/install/remove-a-sql-server-failover-cluster-instance-setup)
- [Add or remove nodes in a failover cluster instance (Setup)](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/install/add-or-remove-nodes-in-a-sql-server-failover-cluster-setup)
