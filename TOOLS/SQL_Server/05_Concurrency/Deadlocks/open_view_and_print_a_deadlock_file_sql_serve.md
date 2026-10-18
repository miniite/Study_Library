---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/open_view_and_print_a_deadlock_file_sql_serve"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/open-view-and-print-a-deadlock-file-sql-server-management-studio"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Open, view, and print a deadlock file in SQL Server Management Studio (SSMS)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/open-view-and-print-a-deadlock-file-sql-server-management-studio)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to capture deadlock information that SQL Server Profiler generates and view it in SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/open-view-and-print-a-deadlock-file-sql-server-management-studio](https://learn.microsoft.com/en-us/sql/relational-databases/performance/open-view-and-print-a-deadlock-file-sql-server-management-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  When SQL Server Profiler generates a deadlock, you can capture and save the deadlock information to a file. After you've saved the deadlock file, you can open it in SQL Server Management Studio to view it or print it.  
  
## Open and view a deadlock file  
  
1. On the **File** menu in SQL Server Management Studio, point to **Open**, and then select **File**.  
  
2. In the **Open File** dialog box, select the .xdl file type in the **Files of type** box. You now have a filtered list of only deadlock files.  
  
## Print a deadlock file  
  
1. On the **File** menu in SQL Server Management Studio, point to **Open**, and then select **File**.  
  
2. In the **Open File** dialog box, select the .xdl file type in the **Files of type** box. You now have a filtered list of only deadlock files.  
  
3. Select the deadlock file you want to print, and select **Open**.  
  
4. On the **File** menu, select **Print**.  
  
## Related content

- [Save deadlock graphs (SQL Server Profiler)](<save_deadlock_graphs_sql_server_profiler.md>)
