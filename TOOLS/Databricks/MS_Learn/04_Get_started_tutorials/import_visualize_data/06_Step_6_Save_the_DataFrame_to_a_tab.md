---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/import_visualize_data/06_Step_6_Save_the_DataFrame_to_a_tab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Import and visualize CSV data from a notebook - Step 6: Save the DataFrame to a table

[← Step 5: Visualize data from notebook](<05_Step_5_Visualize_data_from_noteboo.md>) · [overview ↑](<_index.md>) · section 6/6 of [Tutorial: Import and visualize CSV data from a notebook](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn to use a Databricks notebook to import a CSV file into Unity Catalog, load data into a DataFrame, and visualize data by using Python, Scala, and R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data](https://learn.microsoft.com/en-us/azure/databricks/getting-started/import-visualize-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

To save your DataFrame in Unity Catalog, you must have `CREATE` table privileges on the catalog and schema. For information on permissions in Unity Catalog, see [Privileges and securable objects in Unity Catalog](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-privileges) and [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

1. Copy and paste the following code into an empty notebook cell. This code replaces a space in the column name. [Special characters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names), such as spaces are not allowed in column names. This code uses the Apache Spark `withColumnRenamed()` method.

   ### Python

   ```python
   df = df.withColumnRenamed("First Name", "First_Name")
   df.printSchema
   ```

   ### Scala

   ```scala
   val dfRenamedColumn = df.withColumnRenamed("First Name", "First_Name")
   // when modifying a DataFrame in Scala, you must assign it to a new variable
   dfRenamedColumn.printSchema()
   ```

   ### R

   ```r
   df <- withColumnRenamed(df, "First Name", "First_Name")
   printSchema(df)
   ```
2. Copy and paste the following code into an empty notebook cell. This code saves the contents of the DataFrame to a table in Unity Catalog using the table name variable that you defined at the start of this article.

   ### Python

   ```python
   df.write.mode("overwrite").saveAsTable(f"{path_table}" + "." + f"{table_name}")
   ```

   ### Scala

   ```scala
   dfRenamedColumn.write.mode("overwrite").saveAsTable(s"${pathTable}.${tableName}")
   ```

   ### R

   ```r
   saveAsTable(df, paste(path_table, ".", table_name), mode = "overwrite")
   ```
3. To verify that the table was saved, click **Catalog** in the left sidebar to open the Catalog Explorer UI. Open your catalog and then your schema to verify that the table appears.
4. Click your table to view the table schema on the **Overview** tab.
5. Click **Sample Data** to view 100 rows of data from the table.

## Import and visualize data notebooks

Use one of the following notebooks to perform the steps in this article. Replace `<catalog-name>`, `<schema-name>`, and `<volume-name>` with the catalog, schema, and volume names for a Unity Catalog volume. Optionally replace the `table_name` value with a table name of your choice.

### Python

#### Import data from CSV using Python

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/import-visualize-data-python.html)

### Scala

#### Import data from CSV using Scala

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/import-visualize-data-scala.html)

### R

#### Import data from CSV using R

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/import-visualize-data-sparkr.html)

## Next steps

- To learn about exploratory data analysis (EDA) techniques, see [Tutorial: EDA techniques using Databricks notebooks](<../../06_Data_guides/eda_tutorial/_index.md>).
- To learn about building an ETL (extract, transform, and load) pipeline, see [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<../data_pipeline_get_started/_index.md>) and [Tutorial: Build an ETL pipeline with Apache Spark on the Databricks platform](<../etl_quick_start.md>)

## Additional resources

- [Tutorial: Query and visualize data from a notebook](<../quick_start.md>)
- [Tutorial: Load and transform data using Apache Spark DataFrames](<../../22_Apache_Spark/dataframes/_index.md>)
