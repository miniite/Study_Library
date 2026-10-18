---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_core_tutorial/03_Step_3_Create_and_run_tests"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create, run, and test dbt models locally - Step 3: Create and run tests

[← Step 2: Create and run more complex models](<02_Step_2_Create_and_run_more_complex.md>) · [Step 4: Keep models fresh with materialized views and streaming tables →](<04_Step_4_Keep_models_fresh_with_mate.md>) · section 3/5 of [Tutorial: Create, run, and test dbt models locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to connect your Azure Databricks workspace to dbt Core, an open-source command line tool that enables data teams to transform data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial](https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create *tests*, which are assertions you make about your models. When you run these tests, dbt tells you if each test in your project passes or fails.

There are two type of tests. *Schema tests*, applied in YAML, return the number of records that do not pass an assertion. When this number is zero, all records pass, therefore the tests pass. *Data tests* are specific queries that must return zero records to pass.

1. In the project's `models` directory, create a file named `schema.yml` with the following content. This file includes schema tests that determine whether the specified columns have unique values, are not null, have only the specified values, or a combination.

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
2. In the project's `tests` directory, create a file named `zzz_game_details_check_dates.sql` with the following SQL statement. This file includes a data test to determine whether any games happened outside of the regular season.

   ```sql
   -- This season's games happened between 2020-12-12 and 2021-02-06.
   -- For this test to pass, this query must return no results.

   select date
   from {{ ref('zzz_game_details') }}
   where date < '2020-12-12'
   or date > '2021-02-06'
   ```
3. In the project's `tests` directory, create a file named `zzz_game_details_check_scores.sql` with the following SQL statement. This file includes a data test to determine whether any scores were negative or any games were tied.

   ```sql
   -- This sport allows no negative scores or tie games.
   -- For this test to pass, this query must return no results.

   select home_score, visitor_score
   from {{ ref('zzz_game_details') }}
   where home_score < 0
   or visitor_score < 0
   or home_score = visitor_score
   ```
4. In the project's `tests` directory, create a file named `zzz_win_loss_records_check_records.sql` with the following SQL statement. This file includes a data test to determine whether any teams had negative win or loss records, had more win or loss records than games played, or played more games than were allowed.

   ```sql
   -- Each team participated in 4 games this season.
   -- For this test to pass, this query must return no results.

   select wins, losses
   from {{ ref('zzz_win_loss_records') }}
   where wins < 0 or wins > 4
   or losses < 0 or losses > 4
   or (wins + losses) > 4
   ```
5. With the virtual environment activated, run the `dbt test` command.

   ```bash
   dbt test --models zzz_game_details zzz_win_loss_records
   ```

   ```console
   ...
   ... | 1 of 19 START test accepted_values_zzz_game_details_home__Amsterdam__San_Francisco__Seattle [RUN]
   ... | 1 of 19 PASS accepted_values_zzz_game_details_home__Amsterdam__San_Francisco__Seattle [PASS ...]
   ...
   ... |
   ... | Finished running 19 tests ...

   Completed successfully

   Done. PASS=19 WARN=0 ERROR=0 SKIP=0 TOTAL=19
   ```
