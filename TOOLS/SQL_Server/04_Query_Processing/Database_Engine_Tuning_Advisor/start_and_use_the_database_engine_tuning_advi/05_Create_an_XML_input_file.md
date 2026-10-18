---
id: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor/start_and_use_the_database_engine_tuning_advi/05_Create_an_XML_input_file"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Database_Engine_Tuning_Advisor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and use the Database Engine Tuning Advisor - Create an XML input file

[← Tune a database](<04_Tune_a_database.md>) · [User interface descriptions →](<06_User_interface_descriptions.md>) · section 5/7 of [Start and use the Database Engine Tuning Advisor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to start and use Database Engine Tuning Advisor in SQL Server to create workloads, tune databases, and create XML input files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor](https://learn.microsoft.com/en-us/sql/relational-databases/performance/start-and-use-the-database-engine-tuning-advisor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you are an experienced XML developer, you can create XML-formatted files that Database Engine Tuning Advisor can use to tune workloads. To create these XML files, use your favorite XML tools to edit a sample file or to generate an instance from the Database Engine Tuning Advisor XML schema.  
  
 The Database Engine Tuning Advisor XML schema is available in your Microsoft SQL Server installation in the following location:  
  
 `C:\Program Files\Microsoft SQL Server\100\Tools\Binn\schemas\sqlserver\2004\07\dta\dtaschema.xsd` 
  
 The Database Engine Tuning Advisor XML schema is also available online at this [Microsoft Web site](https://go.microsoft.com/fwlink/?linkid=43100&clcid=0x409).  
  
 This URL takes you to a page where many SQL Server XML schemas are available. Scroll down the page until you reach the row for Database Engine Tuning Advisor.  
  
#### To create an XML input file to tune workloads  
  
1.  Create a workload. You can use a trace file or table by using the tuning template in SQL Server Profiler, or create a Transact-SQL script that reproduces a representative workload for SQL Server. For more information, see [Create a Workload](#Create) earlier in this article.  
  
2.  Create an XML input file by one of the following methods:  
  
    -   Copy and paste one of the [XML Input File Samples &#40;DTA&#41;](https://learn.microsoft.com/en-us/sql/tools/dta/xml-input-file-samples-dta) into your favorite XML editor. Change the values to specify the appropriate arguments for your SQL Server installation, and save the XML file.  
  
    -   Using your favorite XML tool, generate an instance from the Database Engine Tuning Advisor XML schema.  
  
3.  After creating the XML input file, use it as input to the **dta** command-line utility to tune the workload. For information about using XML input files with this utility, see the section [Use the dta utility](#dta) earlier in this article.  
  
> **Note**
>  If you want to use an inline workload, which is a workload that is specified directly in the XML input file, use the sample [XML Input File Sample with Inline Workload &#40;DTA&#41;](https://learn.microsoft.com/en-us/sql/tools/dta/xml-input-file-sample-with-inline-workload-dta).
