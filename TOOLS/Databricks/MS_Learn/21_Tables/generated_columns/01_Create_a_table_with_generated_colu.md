---
id: "TOOLS/Databricks/MS_Learn/21_Tables/generated_columns/01_Create_a_table_with_generated_colu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake generated columns - Create a table with generated columns

[← overview](<_index.md>) · [Partition filter generation →](<02_Partition_filter_generation.md>) · section 1/4 of [Delta Lake generated columns](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Delta Lake generated columns on Azure Databricks automatically compute and store column values from user-defined expressions, enabling derived partitions and reducing write complexity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns](https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows how to create a table with generated columns:

### SQL

```sql
CREATE TABLE default.people10m (
  id INT,
  firstName STRING,
  middleName STRING,
  lastName STRING,
  gender STRING,
  birthDate TIMESTAMP,
  dateOfBirth DATE GENERATED ALWAYS AS (CAST(birthDate AS DATE)),
  ssn STRING,
  salary INT
)
```

### Python

```python
DeltaTable.create(spark) \
  .tableName("default.people10m") \
  .addColumn("id", "INT") \
  .addColumn("firstName", "STRING") \
  .addColumn("middleName", "STRING") \
  .addColumn("lastName", "STRING", comment = "surname") \
  .addColumn("gender", "STRING") \
  .addColumn("birthDate", "TIMESTAMP") \
  .addColumn("dateOfBirth", DateType(), generatedAlwaysAs="CAST(birthDate AS DATE)") \
  .addColumn("ssn", "STRING") \
  .addColumn("salary", "INT") \
  .execute()
```

### Scala

```scala
DeltaTable.create(spark)
  .tableName("default.people10m")
  .addColumn("id", "INT")
  .addColumn("firstName", "STRING")
  .addColumn("middleName", "STRING")
  .addColumn(
    DeltaTable.columnBuilder("lastName")
      .dataType("STRING")
      .comment("surname")
      .build())
  .addColumn("lastName", "STRING", comment = "surname")
  .addColumn("gender", "STRING")
  .addColumn("birthDate", "TIMESTAMP")
  .addColumn(
    DeltaTable.columnBuilder("dateOfBirth")
     .dataType(DateType)
     .generatedAlwaysAs("CAST(dateOfBirth AS DATE)")
     .build())
  .addColumn("ssn", "STRING")
  .addColumn("salary", "INT")
  .execute()
```

## Supported expressions

A generation expression can use any deterministic SQL function that always returns the same result for the same inputs. For example:

- Arithmetic: `base_price * 1.1`
- String functions: `CONCAT(first_name, ' ', last_name)`, `SUBSTRING(col, 1, 3)`
- Date functions: `CAST(birthDate AS DATE)`, `YEAR(eventTime)`

The following function types are not supported:

- User-defined functions
- Aggregate functions
- Window functions
- Functions returning multiple rows
