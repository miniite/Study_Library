---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/04_Step_2_Create_the_sample_data_to_i"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 2: Create the sample data to import in this tutorial

[← Step 1: Create a pipeline](<03_Step_1_Create_a_pipeline.md>) · [Step 3: Incrementally ingest data with Auto Loader →](<05_Step_3_Incrementally_ingest_data_w.md>) · section 4/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This step is not needed if you are importing your own data from an existing source. For this tutorial, generate fake data as an example for the tutorial. Create a notebook to run the Python data generation script. This code only needs to be run once to generate the sample data, so create it within the pipeline's `explorations` folder, which is not run as part of a pipeline update.

Note

This code uses [Faker](https://pypi.org/project/Faker/) to generate the sample CDC data. Faker is available to install automatically, so the tutorial uses `%pip install faker`. You can also set a dependency on faker for the notebook. See  [Add dependencies to the notebook](<../../18_Compute/dependencies/_index.md>).

1. From within the Lakeflow Pipelines Editor, in the asset browser sidebar to the left of the editor, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add**, then choose **Exploration**.
2. Give it a **Name**, such as `Setup data`, select **Python**. You can leave the default destination folder, which is a new `explorations` folder.
3. Click **Create**. This creates a notebook in the new folder.
4. Enter the following code in the first cell. You must change the definition of `<my_catalog>` and `<my_schema>` to match the default catalog and schema that you selected in the previous procedure:

   ```python
   %pip install faker
   # Update these to match the catalog and schema
   # that you used for the pipeline in step 1.
   catalog = "<my_catalog>"
   schema = dbName = db = "<my_schema>"

   spark.sql(f'USE CATALOG `{catalog}`')
   spark.sql(f'USE SCHEMA `{schema}`')
   spark.sql(f'CREATE VOLUME IF NOT EXISTS `{catalog}`.`{db}`.`raw_data`')
   volume_folder =  f"/Volumes/{catalog}/{db}/raw_data"

   try:
     dbutils.fs.ls(volume_folder+"/customers")
   except:
     print(f"folder doesn't exist, generating the data under {volume_folder}...")
     from pyspark.sql import functions as F
     from faker import Faker
     from collections import OrderedDict
     import uuid
     fake = Faker()
     import random

     fake_firstname = F.udf(fake.first_name)
     fake_lastname = F.udf(fake.last_name)
     fake_email = F.udf(fake.ascii_company_email)
     fake_date = F.udf(lambda:fake.date_time_this_month().strftime("%m-%d-%Y %H:%M:%S"))
     fake_address = F.udf(fake.address)
     operations = OrderedDict([("APPEND", 0.5),("DELETE", 0.1),("UPDATE", 0.3),(None, 0.01)])
     fake_operation = F.udf(lambda:fake.random_elements(elements=operations, length=1)[0])
     fake_id = F.udf(lambda: str(uuid.uuid4()) if random.uniform(0, 1) < 0.98 else None)

     df = spark.range(0, 100000).repartition(100)
     df = df.withColumn("id", fake_id())
     df = df.withColumn("firstname", fake_firstname())
     df = df.withColumn("lastname", fake_lastname())
     df = df.withColumn("email", fake_email())
     df = df.withColumn("address", fake_address())
     df = df.withColumn("operation", fake_operation())
     df_customers = df.withColumn("operation_date", fake_date())
     df_customers.repartition(100).write.format("json").mode("overwrite").save(volume_folder+"/customers")
   ```
5. To generate the dataset used in the tutorial, type **Shift** + **Enter** to run the code:
6. Optional. To preview the data used in this tutorial, enter the following code in the next cell and run the code. Update the catalog and schema to match the path from the previous code.

   ```python
   # Update these to match the catalog and schema
   # that you used for the pipeline in step 1.
   catalog = "<my_catalog>"
   schema = "<my_schema>"

   display(spark.read.json(f"/Volumes/{catalog}/{schema}/raw_data/customers"))
   ```

This generates a large data set (with fake CDC data) that you can use in the rest of the tutorial. In the next step, ingest the data using Auto Loader.
