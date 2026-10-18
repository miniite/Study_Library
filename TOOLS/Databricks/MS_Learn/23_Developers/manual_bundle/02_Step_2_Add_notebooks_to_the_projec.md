---
id: "TOOLS/Databricks/MS_Learn/23_Developers/manual_bundle/02_Step_2_Add_notebooks_to_the_projec"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a bundle manually - Step 2: Add notebooks to the project

[← Requirements](<01_Requirements.md>) · [Step 3: Add a bundle configuration schema file to the project →](<03_Step_3_Add_a_bundle_configuration.md>) · section 2/6 of [Create a bundle manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Create a bundle from scratch.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you add two notebooks to your project. The first notebook gets a list of trending baby names since 2007 from the New York State Department of Health's public data sources. See [Baby Names: Trending by Name: Beginning 2007](https://health.data.ny.gov/Health/Baby-Names-Beginning-2007/jxy9-yhdk) on the department's website. The first notebook then saves this data to your Azure Databricks Unity Catalog volume named `my-volume` in a schema named `default` in a catalog named `main`. The second notebook queries the saved data and displays aggregated counts of the baby names by first name and sex for 2014.

1. From the directory's root, create the first notebook, a file named `retrieve-baby-names.py`.
2. Add the following code to the `retrieve-baby-names.py` file:

   ```python
   # Databricks notebook source
   import requests

   response = requests.get('http://health.data.ny.gov/api/views/jxy9-yhdk/rows.csv')
   csvfile = response.content.decode('utf-8')
   dbutils.fs.put("/Volumes/main/default/my-volume/babynames.csv", csvfile, True)
   ```
3. Create the second notebook, a file named `filter-baby-names.py`, in the same directory.
4. Add the following code to the `filter-baby-names.py` file:

   ```python
   # Databricks notebook source
   babynames = spark.read.format("csv").option("header", "true").option("inferSchema", "true").load("/Volumes/main/default/my-volume/babynames.csv")
   babynames.createOrReplaceTempView("babynames_table")
   years = spark.sql("select distinct(Year) from babynames_table").toPandas()['Year'].tolist()
   years.sort()
   dbutils.widgets.dropdown("year", "2014", [str(x) for x in years])
   display(babynames.filter(babynames.Year == dbutils.widgets.get("year")))
   ```
