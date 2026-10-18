---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Store/query_store_usage_scenarios/04_Keep_performance_stability_during"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Store"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Store Usage Scenarios - Keep performance stability during upgrade

[← A/B testing](<03_A_B_testing.md>) · [Identify and improve ad hoc workloads →](<05_Identify_and_improve_ad_hoc_worklo.md>) · section 4/5 of [Query Store Usage Scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how Query Store can be used to track and ensure predictable workload performance. Consider several examples in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios](https://learn.microsoft.com/en-us/sql/relational-databases/performance/query-store-usage-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query Optimizer changes are tied to the latest [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database), so plans are not changed right at point of upgrade but rather when a user changes the `COMPATIBILITY_LEVEL` to the latest one. This capability, in combination with Query Store gives you a great level of control over the query performance in the upgrade process. Recommended upgrade workflow is shown in the following picture:  
  
![Diagram showing the recommended upgrade workflow.](<../../../_media/query_store_usage_5_b54278.png>)  
  
1.  Upgrade SQL Server without changing the database compatibility level. It doesn't expose the latest Query Optimizer changes but still provides newer SQL Server features including Query Store.  
  
2.  Enable the Query Store. For more information, see [Keep Query Store adjusted to your workload](<../best_practice_with_the_query_store/_index.md>).

3.  Allow Query Store to capture queries and plans, and establishes a performance baseline with the source/previous database compatibility level. Stay at this step long enough to capture all plans and get a stable baseline. This can be the duration of a usual business cycle for a production workload.  
  
4.  Move to latest database compatibility level: get your workload exposed to the latest Query Optimizer, to potentially create new plans.  
  
5.  Use Query Store for analysis and regression fixes: usually, the new Query Optimizer improvements should produce better plans. However, Query Store will provide an easy way to identify plan choice regressions and fix them using a plan forcing mechanism. Starting with SQL Server 2017 (14.x), when using the [Automatic Plan Correction](<../../Automatic_Tuning/automatic_tuning/02_Automatic_plan_correction.md#automatic-plan-correction>) feature, this step becomes automatic.  

    a.  For cases where there are regressions, force the previously known good plan in the Query Store.  
  
    b.  If there are query plans that fail to force, or if performance is still insufficient, consider reverting the [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database) to the prior setting, and then engaging Microsoft Customer Support.  
    
> **Tip**
> Use SQL Server Management Studio *Upgrade Database* task to upgrade the [database compatibility level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level#compatibility-levels-and-database-engine-upgrades) of the database. See [Upgrading Databases by using the Query Tuning Assistant](<../../Tuning_Methodology/upgrade_dbcompat_using_qta/_index.md>) for details.
