---
id: "TOOLS/SQL_Server/04_Query_Processing/Plan_Guides/plan_guides/02_Plan_Guide_Matching_Requirements"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Plan_Guides"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/plan-guides"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan Guides - Plan Guide Matching Requirements

[← Types of Plan Guides](<01_Types_of_Plan_Guides.md>) · [Related Tasks →](<03_Related_Tasks.md>) · section 2/3 of [Plan Guides](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about plan guides, which let you optimize the performance of queries without directly changing the text of the query in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/plan-guides](https://learn.microsoft.com/en-us/sql/relational-databases/performance/plan-guides); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Plan guides are scoped to the database in which they are created. Therefore, only plan guides that are in the database that is current when a query executes can be matched to the query. For example, if `AdventureWorks2025` is the current database and the following query executes:  
  
 ```sql
 SELECT FirstName, LastName FROM Person.Person;
 ```  
  
 Only plan guides in the `AdventureWorks2025` database are eligible to be matched to this query. However, if `AdventureWorks2025` is the current database and the following statements are run:  
  
 ```sql
 USE DB1; 
 SELECT FirstName, LastName FROM Person.Person;
 ```  
  
 Only plan guides in `DB1` are eligible to be matched to the query because the query is executing in the context of `DB1`.  
  
 For SQL- or TEMPLATE-based plan guides, SQL Server matches the values for the @module_or_batch and @params arguments to a query by comparing the two values character by character. This means you must provide the text exactly as SQL Server receives it in the actual batch.  
  
 When @type = 'SQL' and @module_or_batch is set to NULL, the value of @module_or_batch is set to the value of @stmt. This means that the value for *statement_text* must be provided in the identical format, character-for-character, as it is submitted to SQL Server. No internal conversion is performed to facilitate this match.  
  
 When both a regular (SQL or OBJECT) plan guide and a TEMPLATE plan guide can apply to a statement, only the regular plan guide will be used.  
  
> **Note**
>  The batch that contains the statement on which you want to create a plan guide cannot contain a USE *database* statement.

## Plan Guide Effect on the Plan Cache

Creating a plan guide on a module removes the query plan for that module from the plan cache. Creating a plan guide of type OBJECT or SQL on a batch removes the query plan for a batch that has the same hash value. Creating a plan guide of type TEMPLATE removes all single-statement batches from the plan cache within that database.
