---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_cloud/07_Tutorial_Step_5_Clean_up"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to dbt Cloud - Tutorial - Step 5: Clean up

[← Tutorial - Step 4: Keep models fresh with materialized views and streaming tables](<06_Tutorial_Step_4_Keep_models_fresh.md>) · [Next steps →](<08_Next_steps.md>) · section 7/9 of [Connect to dbt Cloud](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn how to connect your Azure Databricks workspace to dbt Cloud, a hosted service that helps data analysts and engineers productionize dbt deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can delete the tables and views you created for this example by running the following SQL code.

If you are connecting to a cluster, you can run this SQL code from a [notebook](<../../20_Notebooks/notebooks_manage.md#create-a-notebook>) that is attached to the cluster, specifying SQL as the default language for the notebook. If you are connecting to a SQL warehouse, you can run this SQL code from a [query](<../../09_Data_warehousing/write_queries.md#create-a-query>).

```sql
DROP TABLE zzz_game_opponents;
DROP TABLE zzz_game_scores;
DROP TABLE zzz_games;
DROP TABLE zzz_teams;
DROP TABLE zzz_game_details;
DROP VIEW zzz_win_loss_records;

DROP MATERIALIZED VIEW diamonds_prices_mv;
DROP TABLE diamonds_raw_stream;
DROP TABLE diamonds;
DROP TABLE diamonds_four_cs;
DROP VIEW diamonds_list_colors;
DROP VIEW diamonds_prices;
```

Note

If you didn't complete [Step 4](#materialized-views), omit the `DROP MATERIALIZED VIEW diamonds_prices_mv` and `DROP TABLE diamonds_raw_stream` statements.
