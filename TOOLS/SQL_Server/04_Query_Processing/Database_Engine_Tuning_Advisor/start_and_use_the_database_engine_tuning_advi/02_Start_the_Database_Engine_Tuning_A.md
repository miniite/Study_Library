---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/start_and_use_the_database_engine_tuning_advi/02_Start_the_Database_Engine_Tuning_A"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and use the Database Engine Tuning Advisor - Start the Database Engine Tuning Advisor

[← Initialize the Database Engine Tuning Advisor](<01_Initialize_the_Database_Engine_Tun.md>) · [Create a workload →](<03_Create_a_workload.md>) · section 2/7 of [Start and use the Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to start and use Database Engine Tuning Advisor in SQL Server to create workloads, tune databases, and create XML input files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can start the Database Engine Tuning Advisor graphical user interface (GUI) in several different ways to support database tuning in a variety of scenarios. The different ways to start Database Engine Tuning Advisor include: from the **Start** menu, from the **Tools** menu in SQL Server Management Studio, from the Query Editor in SQL Server Management Studio, and from the **Tools** menu in SQL Server Profiler. When you first start Database Engine Tuning Advisor, the application displays a **Connect to Server** dialog box where you can specify the SQL Server instance to which you want to connect.  
  
> **Warning**
>  Do not start Database Engine Tuning Advisor when SQL Server is running in single-user mode. If you attempt to start it while the server is in single-user mode, an error will be returned and Database Engine Tuning Advisor will not start. For more information about single-user mode, see [Start SQL Server in Single-User Mode](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/start-sql-server-in-single-user-mode).  
  
#### To start Database Engine Tuning Advisor from the Windows Start menu  
  
1.  On the **Start** menu, point to **All Programs**, point to **Microsoft SQL Server**, point to **Performance Tools**, and then select **Database Engine Tuning Advisor**.  
  
#### To start the Database Engine Tuning Advisor in SQL Server Management Studio  
  
1.  On the SQL Server Management Studio **Tools** menu, select **Database Engine Tuning Advisor**.  
  
#### To start the Database Engine Tuning Advisor from the SQL Server Management Studio query editor  
  
1.  Open a Transact-SQL script file in SQL Server Management Studio. For more information, see [Query and Text Editors &#40;SQL Server Management Studio&#41;](https://learn.microsoft.com/en-us/ssms/f1-help/database-engine-query-editor-sql-server-management-studio).  
  
2.  Select a query in the Transact-SQL script, or select the entire script, right-click the selection, and choose **Analyze Query in Database Engine Tuning Advisor**. The Database Engine Tuning Advisor GUI opens and imports the script as an XML file workload. You can specify a session name and tuning options to tune the selected Transact-SQL queries as your workload.  
  
#### To start the Database Engine Tuning Advisor in SQL Server Profiler  
  
1.  On the SQL Server Profiler **Tools** menu, select **Database Engine Tuning Advisor**.
