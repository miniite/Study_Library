---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/start_and_use_the_database_engine_tuning_advi/01_Initialize_the_Database_Engine_Tun"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and use the Database Engine Tuning Advisor - Initialize the Database Engine Tuning Advisor

[← overview](<_index.md>) · [Start the Database Engine Tuning Advisor →](<02_Start_the_Database_Engine_Tuning_A.md>) · section 1/7 of [Start and use the Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to start and use Database Engine Tuning Advisor in SQL Server to create workloads, tune databases, and create XML input files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On first use, a user who is member of the **sysadmin** fixed server role must initialize the Database Engine Tuning Advisor. This is because several system tables must be created in the `msdb` database to support tuning operations. Initialization also enables users that are members of the **db_owner** fixed database role to tune workloads on tables in databases that they own.  
  
 A user that has system administrator permissions must perform either of the following actions:  
  
-   Use the Database Engine Tuning Advisor graphical user interface to connect to an instance of SQL Server. For more information, see [Start the Database Engine Tuning Advisor](#Start) later in this article.  
  
-   Use the **dta** utility to tune the first workload. For more information, see [Use the dta utility](#dta) later in this article.
