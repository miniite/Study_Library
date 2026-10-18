---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_core_tutorial/05_Step_5_Clean_up"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create, run, and test dbt models locally - Step 5: Clean up

[← Step 4: Keep models fresh with materialized views and streaming tables](<04_Step_4_Keep_models_fresh_with_mate.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Create, run, and test dbt models locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to connect your Azure Databricks workspace to dbt Core, an open-source command line tool that enables data teams to transform data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial](https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can delete the tables and views you created for this example by running the following SQL code.

If you are connecting to a cluster, you can run this SQL code from a [notebook](<../../20_Notebooks/notebooks_manage.md#create-a-notebook>) that is connected to the cluster, specifying SQL as the default language for the notebook. If you are connecting to a SQL warehouse, you can run this SQL code from a [query](<../../09_Data_warehousing/write_queries.md#create-a-query>).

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

## Troubleshooting

For information about common issues when using dbt Core with Azure Databricks and how to resolve them, see [Getting help](https://docs.getdbt.com/docs/guides/getting-help) on the dbt Labs website.

## Next steps

- Run dbt Core projects as Azure Databricks job tasks. See [Use dbt transformations in Lakeflow Jobs](<../../07_Data_Engineering/use_dbt_in_workflows/_index.md>).
- Learn more about the materializations that keep your data fresh. See [Use standalone materialized views](<../../09_Data_warehousing/materialized/_index.md>) and [Use standalone streaming tables](<../../09_Data_warehousing/streaming/_index.md>).

## Additional resources

Explore the following resources on the dbt Labs website:

- [Databricks configurations, including materialized views and streaming tables](https://docs.getdbt.com/reference/resource-configs/databricks-configs#materialized-views-and-streaming-tables)
- [dbt models](https://docs.getdbt.com/docs/building-a-dbt-project/building-models)
- [Test dbt projects](https://docs.getdbt.com/docs/building-a-dbt-project/tests)
- [Use Jinja, a templating language, for programming SQL in your dbt projects](https://docs.getdbt.com/docs/building-a-dbt-project/jinja-macros)
- [dbt best practices](https://docs.getdbt.com/docs/guides/best-practices)
- [dbt Cloud, a hosted version of dbt](https://docs.getdbt.com/docs/dbt-cloud/cloud-overview)
