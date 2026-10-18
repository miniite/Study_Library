---
id: "TOOLS/SQL_Server/04_Query_Processing/Plan_Guides/plan_guides/03_Related_Tasks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Plan_Guides"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/plan-guides"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan Guides - Related Tasks

[← Plan Guide Matching Requirements](<02_Plan_Guide_Matching_Requirements.md>) · [overview ↑](<_index.md>) · section 3/3 of [Plan Guides](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about plan guides, which let you optimize the performance of queries without directly changing the text of the query in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/plan-guides](https://learn.microsoft.com/en-us/sql/relational-databases/performance/plan-guides); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

|Task|Topic|  
|----------|-----------|  
|Describes how to create a plan guide.|[Create a New Plan Guide](<../create_a_new_plan_guide.md>)|  
|Describes how to create a plan guide for parameterized queries.|[Create a Plan Guide for Parameterized Queries](<../create_a_plan_guide_for_parameterized_queries.md>)|  
|Describes how to control query parameterization behavior by using plan guides.|[Specify Query Parameterization Behavior by Using Plan Guides](<../specify_query_parameterization_behavior_by_us.md>)|  
|Describes how to include a fixed query plan in a plan guide.|[Apply a Fixed Query Plan to a Plan Guide](<../apply_a_fixed_query_plan_to_a_plan_guide.md>)|  
|Describes how to specify query hints in a plan guide.|[Attach Query Hints to a Plan Guide](<../attach_query_hints_to_a_plan_guide.md>)|  
|Describes how to view plan guide properties.|[View Plan Guide Properties](<../view_plan_guide_properties.md>)|  
|Describes how to use SQL Server Profiler to create and test plan guides.|[Use SQL Server Profiler to Create and Test Plan Guides](<../use_sql_server_profiler_to_create_and_test_pl.md>)|  
|Describes how to validate plan guides.|[Validate Plan Guides After Upgrade](<../validate_plan_guides_after_upgrade.md>)|

## Related content

- [sys.sp_create_plan_guide (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-create-plan-guide-transact-sql)
- [sys.sp_create_plan_guide_from_handle (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-create-plan-guide-from-handle-transact-sql)
- [sys.sp_control_plan_guide (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-control-plan-guide-transact-sql)
- [sys.plan_guides (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-plan-guides-transact-sql)
- [sys.fn_validate_plan_guide (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-validate-plan-guide-transact-sql)
