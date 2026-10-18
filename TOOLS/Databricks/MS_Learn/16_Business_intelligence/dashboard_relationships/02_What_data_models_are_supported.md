---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/dashboard_relationships/02_What_data_models_are_supported"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard relationships - What data models are supported?

[← What problem do relationships solve? + How do dashboard relationships work?](<01_What_problem_do_relationships_solv.md>) · [How do cross-dataset measures work? →](<03_How_do_cross_dataset_measures_work.md>) · section 2/4 of [Dashboard relationships](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Dashboard relationships build multi-fact semantic models scoped to an AI/BI dashboard by defining how datasets join, without pre-joining data in SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/dashboard-relationships/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dashboard relationships perform query-time joins between tables based on the specified cardinality of the relationship. You can join fact tables through a conformed dimension (a dimension shared by more than one fact table), but not directly to each other through many-to-many joins.

![Two supported patterns: a snowflake schema where Line items joins Orders and Categories and Orders joins Customers, and shared dimensions where Orders and Shipments both join Regions and Customers](<../../_media/dashboard_relationships_supported_snowfl_1a5734.png>)

The following table describes the supported and unsupported patterns, and how to resolve unsupported patterns when they occur:

| Pattern | Supported | What it looks like | Resolution |
| --- | --- | --- | --- |
| Snowflake schema | ✅ Yes | A fact table joins a chain of dimensions, for example `Line items` → `Orders` → `Customers` | None needed |
| Shared dimensions | ✅ Yes | Two fact tables join the same conformed dimension, for example `Orders` and `Shipments` both join `Regions` | None needed |
| Ambiguous join path | ❌ No | A dimension reachable from one fact table by more than one route, for example `Orders` reaches `Country` through both `Regions` and `Customers` | Alias one route, for example `Country (region)` and `Country (customer)` |
| Cyclic relationship | ❌ No | A closed loop of joins with no single unambiguous path, for example `A` → `B` → `C` → back to `A` | Alias one table in the loop to break the cycle |

### How do I resolve ambiguous and cyclic join paths?

Aliasing works because each aliased copy of a table is a distinct node in the graph, so every join path leads to exactly one target. The two unsupported patterns each create a different kind of duplicate path, and aliasing removes it.

An ambiguous join path happens when a fact table can reach the same dimension through more than one route. For example, `Orders` reaches `Country` both through `Regions` and through `Customers`, so a query that groups orders by country has two candidate joins and no way to choose between them. To resolve it, alias the dimension once per route, such as `Country (region)` and `Country (customer)`. Each route then points at its own copy, so a field like customer country resolves to exactly one path.

![Figure 2: An ambiguous join path where Orders reaches Country through both Regions and Customers, and the resolution that aliases the dimension into Country (region) and Country (customer)](<../../_media/dashboard_relationships_ambiguous_join_p_076491.png>)

*Figure 2. Aliasing the shared dimension gives each route its own target, so the join path is unambiguous.*

A cyclic relationship is a closed loop of joins. If `Orders` joins `Regions`, `Regions` joins `Customers`, and `Customers` joins back to `Orders`, the loop gives the query engine no unambiguous place to start or stop, so it can't resolve the joins. To resolve it, alias one table in the loop to break it into a single path the query engine can follow from end to end. In Figure 3, `A`, `B`, and `C` stand for any three tables in such a loop, and `A′` is the alias that breaks it.

![Figure 3: A cyclic relationship where tables A, B, and C form a closed loop, and the resolution that aliases table A as A prime to break the loop](<../../_media/dashboard_relationships_cyclic_61ab84_38d70c.png>)

*Figure 3. Aliasing one table in the loop breaks the cycle into a single traversable path.*
