---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/database_engine_tuning_advisor/02_DTA_Components_and_Concepts"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database Engine Tuning Advisor - DTA Components and Concepts

[← Database Engine Tuning Advisor benefits](<01_Database_Engine_Tuning_Advisor_ben.md>) · [Limitations and Restrictions →](<03_Limitations_and_Restrictions.md>) · section 2/5 of [Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use Database Engine Tuning Advisor to troubleshoot, tune a large set of queries, analyze design changes, and manage storage space in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Database Engine Tuning Advisor Graphical User Interface**  
 An easy-to-use interface in which you can specify the workload and select various tuning options.  
  
 **dta** Utility  
 The command prompt version of Database Engine Tuning Advisor. The **dta** utility is designed to allow you to use Database Engine Tuning Advisor functionality in applications and scripts.  
  
 **workload**  
 A Transact-SQL script file, trace file, or trace table that contains a representative workload for the databases you want to tune. Beginning with SQL Server 2012 (11.x), you can specify the plan cache as the workload.  Beginning with SQL Server 2016 (13.x), you can [specify the Query Store as the workload](<../../Query_Store/tuning_database_using_workload_from_query_sto.md>). 
  
 **XML input file**  
 A XML-formatted file that Database Engine Tuning Advisor can use to tune workloads. The XML input file supports advanced tuning options that are not available in either the GUI or **dta** utility.
