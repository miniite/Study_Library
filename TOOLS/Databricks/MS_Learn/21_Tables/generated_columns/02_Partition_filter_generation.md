---
id: "TOOLS/Databricks/MS_Learn/21_Tables/generated_columns/02_Partition_filter_generation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta Lake generated columns - Partition filter generation

[← Create a table with generated columns](<01_Create_a_table_with_generated_colu.md>) · [Identity columns →](<03_Identity_columns.md>) · section 2/4 of [Delta Lake generated columns](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Delta Lake generated columns on Azure Databricks automatically compute and store column values from user-defined expressions, enabling derived partitions and reducing write complexity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns](https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends liquid clustering for all new Delta Lake tables. See [Use liquid clustering for tables](<../clustering/_index.md>).

When you partition a table using a generated column and query on the base column, Delta Lake automatically derives partition filters if possible. You aren't required to filter on the generated partition column explicitly. Delta Lake infers the partition range from the base column value.

Photon is required in Databricks Runtime 10.4 LTS and below. Photon is not required in Databricks Runtime 11.3 LTS and above.

Partition filter generation is supported for the following expressions:

- `CAST(col AS DATE)` and the type of `col` is `TIMESTAMP`.
- `YEAR(col)` and the type of `col` is `TIMESTAMP`.
- Two partition columns defined by `YEAR(col), MONTH(col)` and the type of `col` is `TIMESTAMP`.
- Three partition columns defined by `YEAR(col), MONTH(col), DAY(col)` and the type of `col` is `TIMESTAMP`.
- Four partition columns defined by `YEAR(col), MONTH(col), DAY(col), HOUR(col)` and the type of `col` is `TIMESTAMP`.
- `SUBSTRING(col, pos, len)` and the type of `col` is `STRING`
- `DATE_FORMAT(col, format)` and the type of `col` is `TIMESTAMP`.
  - You can only use date formats with the following patterns: `yyyy-MM` and `yyyy-MM-dd-HH`.
  - In Databricks Runtime 10.4 LTS and above, you can also use the following pattern: `yyyy-MM-dd`.

### Example: single partition

For example, given the following table:

```sql
CREATE TABLE events(
eventId BIGINT,
data STRING,
eventType STRING,
eventTime TIMESTAMP,
eventDate date GENERATED ALWAYS AS (CAST(eventTime AS DATE))
)
PARTITIONED BY (eventType, eventDate)
```

If you then run the following query:

```sql
SELECT * FROM events
WHERE eventTime >= "2020-10-01 00:00:00" AND eventTime <= "2020-10-01 12:00:00"
```

Delta Lake automatically generates a partition filter so that the preceding query only reads the data in partition `date=2020-10-01` even if a partition filter is not specified.

Use an [EXPLAIN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain) clause and check the provided plan to see whether Delta Lake automatically generates any partition filters.

### Example: multiple partitions

For example, given the following table:

```sql
CREATE TABLE events(
eventId BIGINT,
data STRING,
eventType STRING,
eventTime TIMESTAMP,
year INT GENERATED ALWAYS AS (YEAR(eventTime)),
month INT GENERATED ALWAYS AS (MONTH(eventTime)),
day INT GENERATED ALWAYS AS (DAY(eventTime))
)
PARTITIONED BY (eventType, year, month, day)
```

If you then run the following query:

```sql
SELECT * FROM events
WHERE eventTime >= "2020-10-01 00:00:00" AND eventTime <= "2020-10-01 12:00:00"
```

Delta Lake automatically generates a partition filter so that the preceding query only reads the data in partition `year=2020/month=10/day=01` even if a partition filter is not specified.

Use an [EXPLAIN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-explain) clause and check the provided plan to see whether Delta Lake automatically generates any partition filters.
