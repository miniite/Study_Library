---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_cloud/05_Tutorial_Step_3_Create_and_run_tes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to dbt Cloud - Tutorial - Step 3: Create and run tests

[← Tutorial - Step 2: Create and run more complex models](<04_Tutorial_Step_2_Create_and_run_mor.md>) · [Tutorial - Step 4: Keep models fresh with materialized views and streaming tables →](<06_Tutorial_Step_4_Keep_models_fresh.md>) · section 5/9 of [Connect to dbt Cloud](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how to connect your Azure Databricks workspace to dbt Cloud, a hosted service that helps data analysts and engineers productionize dbt deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create *tests*, which are assertions you make about your models. When you run these tests, dbt tells you if each test in your project passes or fails.

There are two type of tests. *Schema tests*, written in YAML, return the number of records that do not pass an assertion. When this number is zero, all records pass, therefore the tests pass. *Data tests* are specific queries that must return zero records to pass.

1. Create the schema tests: Click ![Create New File icon](<../../_media/dbt_cloud_create_new_file_46c4d3_26bf08.png>) (**Create New File**) in the upper-right corner.
2. In the text editor, enter the following content. This file includes schema tests that determine whether the specified columns have unique values, are not null, have only the specified values, or a combination.

   ```yaml
   version: 2

   models:
     - name: zzz_game_details
       columns:
         - name: game_id
           tests:
             - unique
             - not_null
         - name: home
           tests:
             - not_null
             - accepted_values:
                 values: ['Amsterdam', 'San Francisco', 'Seattle']
         - name: visitor
           tests:
             - not_null
             - accepted_values:
                 values: ['Amsterdam', 'San Francisco', 'Seattle']
         - name: home_score
           tests:
             - not_null
         - name: visitor_score
           tests:
             - not_null
         - name: winner
           tests:
             - not_null
             - accepted_values:
                 values: ['Amsterdam', 'San Francisco', 'Seattle']
         - name: date
           tests:
             - not_null
     - name: zzz_win_loss_records
       columns:
         - name: team
           tests:
             - unique
             - not_null
             - relationships:
                 to: ref('zzz_game_details')
                 field: home
         - name: wins
           tests:
             - not_null
         - name: losses
           tests:
             - not_null
   ```
3. Click **Save As**.
4. For the filename, enter `models/schema.yml`, and then click **Create**.
5. Create the first data test: Click ![Create New File icon](<../../_media/dbt_cloud_create_new_file_46c4d3_26bf08.png>) (**Create New File**) in the upper-right corner.
6. In the text editor, enter the following SQL statement. This file includes a data test to determine whether any games happened outside of the regular season.

   ```sql
   -- This season's games happened between 2020-12-12 and 2021-02-06.
   -- For this test to pass, this query must return no results.

   select date
   from zzz_game_details
   where date < '2020-12-12'
   or date > '2021-02-06'
   ```
7. Click **Save As**.
8. For the filename, enter `tests/zzz_game_details_check_dates.sql`, and then click **Create**.
9. Create a second data test: Click ![Create New File icon](<../../_media/dbt_cloud_create_new_file_46c4d3_26bf08.png>) (**Create New File**) in the upper-right corner.
10. In the text editor, enter the following SQL statement. This file includes a data test to determine whether any scores were negative or any games were tied.

    ```sql
    -- This sport allows no negative scores or tie games.
    -- For this test to pass, this query must return no results.

    select home_score, visitor_score
    from zzz_game_details
    where home_score < 0
    or visitor_score < 0
    or home_score = visitor_score
    ```
11. Click **Save As**.
12. For the filename, enter `tests/zzz_game_details_check_scores.sql`, and then click **Create**.
13. Create a third data test: Click ![Create New File icon](<../../_media/dbt_cloud_create_new_file_46c4d3_26bf08.png>) (**Create New File**) in the upper-right corner.
14. In the text editor, enter the following SQL statement. This file includes a data test to determine whether any teams had negative win or loss records, had more win or loss records than games played, or played more games than were allowed.

    ```sql
    -- Each team participated in 4 games this season.
    -- For this test to pass, this query must return no results.

    select wins, losses
    from zzz_win_loss_records
    where wins < 0 or wins > 4
    or losses < 0 or losses > 4
    or (wins + losses) > 4
    ```
15. Click **Save As**.
16. For the filename, enter `tests/zzz_win_loss_records_check_records.sql`, and then click **Create**.
17. Run the tests: In the command line, run the `dbt test` command.
