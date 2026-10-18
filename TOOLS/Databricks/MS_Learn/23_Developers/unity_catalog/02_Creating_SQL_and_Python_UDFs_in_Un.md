---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/02_Creating_SQL_and_Python_UDFs_in_Un"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Creating SQL and Python UDFs in Unity Catalog

[← Requirements](<01_Requirements.md>) · [Use a named handler in a scalar Python UDF →](<03_Use_a_named_handler_in_a_scalar_Py.md>) · section 2/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a SQL or Python UDF in Unity Catalog, users need USAGE and CREATE permission on the schema and USAGE permission on the catalog. See [Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>) for more details.

To run a UDF, users need EXECUTE permission on the UDF. Users also need USAGE permission on the schema and catalog.

To create and register a UDF in a Unity Catalog schema, the function name must follow the format `catalog.schema.function_name`. Alternatively, you can select the correct catalog and schema in the SQL Editor.
In this case, your function name must not have `catalog.schema` prepended to it:

![Creating a UDF with the catalog and schema pre-selected.](<../../_media/create_uc_udf_3bba24_ef8fb6.png>)

The following example registers a new function to the `my_schema` schema in the `my_catalog` catalog:

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.calculate_bmi(weight DOUBLE, height DOUBLE)
RETURNS DOUBLE
LANGUAGE SQL
RETURN
SELECT weight / (height * height);
```

Python UDFs for Unity Catalog use statements offset by double dollar signs (`$$`). You must specify a data type mapping. The following example registers a UDF that calculates body mass index:

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.calculate_bmi(weight_kg DOUBLE, height_m DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
AS $$
return weight_kg / (height_m ** 2)
$$;
```

You can now use this Unity Catalog function in your SQL queries or PySpark code:

```sql
SELECT person_id, my_catalog.my_schema.calculate_bmi(weight_kg, height_m) AS bmi
FROM person_data;
```

See [Row filter examples](<../../27_Unity_Catalog/manually_apply/03_Row_filter_examples.md#row-filter-examples>) and [Column mask examples](<../../27_Unity_Catalog/manually_apply/05_Column_mask_examples.md#column-mask-examples>) for more UDF examples.
