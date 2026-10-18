---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_sql_lookup_tutorial/04_Step_3_Create_the_lookup_query"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a control table to drive a For each job - Step 3: Create the lookup query

[← Step 2: Write the analysis logic](<03_Step_2_Write_the_analysis_logic.md>) · [Step 4: Create and configure the job →](<05_Step_4_Create_and_configure_the_jo.md>) · section 4/6 of [Use a control table to drive a For each job](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Scale data ingestion across hundreds of sources using a metadata-driven control table with SQL and For each tasks in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The lookup task reads the control table through a saved query. As in Step 2, create and save the query in the SQL editor now, then attach it to the lookup task in Step 4.

1. In your Azure Databricks workspace, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** > ![Query icon.](<../../_media/queryicon_8fa8bb_c91d7f.svg>) **Query** to open the SQL editor.
2. Enter the following, using the same catalog you chose in Step 1:

   ```sql
   SELECT property_type, min_price FROM <catalog-name>.config.property_segments;
   ```

   The name is fully qualified because the SQL warehouse that runs this query might default to a different catalog than the one you created the table in.
3. Click the title `New Query <date>` in the tab heading of your SQL file, and give it the name `read_segments`. Then click **Save** to move it to a folder where you want to store it.
