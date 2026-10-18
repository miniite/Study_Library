---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_sql_ref_apply_changes_into/01_Syntax"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AUTO CDC INTO (pipelines) - Syntax

[← overview](<_index.md>) · [Parameters →](<02_Parameters.md>) · section 1/3 of [AUTO CDC INTO (pipelines)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Read changes from a CDC source and apply them to a streaming table in Lakeflow pipelines SQL with the `AUTO CDC ... INTO` statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-sql-ref-apply-changes-into); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

```
CREATE OR REFRESH STREAMING TABLE table_name;

CREATE FLOW flow_name AS AUTO CDC [ONCE] INTO table_name
FROM source
KEYS (keys)
[IGNORE NULL UPDATES [ON {columnList | * EXCEPT (exceptColumnList)}]]
[APPLY AS DELETE WHEN condition]
[APPLY AS TRUNCATE WHEN condition]
SEQUENCE BY orderByColumn
[SYSTEM SEQUENCE BY systemOrderByColumn]
[COLUMNS {columnList | * EXCEPT (exceptColumnList)}]
[STORED AS {SCD TYPE 1 | SCD TYPE 2 | BITEMPORAL}]
[TRACK HISTORY ON {columnList | * EXCEPT (exceptColumnList)}]
[COLUMNS TO UPDATE columnName]
```

You define data quality constraints for the target using the same `CONSTRAINT` clause as other pipeline queries. See [Manage data quality with pipeline expectations](<../expectations/_index.md>).

The default behavior for `INSERT` and `UPDATE` events is to *upsert* CDC events from the source: update any rows in the target table that match the specified key(s) or insert a new row when a matching record does not exist in the target table. Handling for `DELETE` events can be specified with the `APPLY AS DELETE WHEN` condition.

Important

You must declare a target streaming table to apply the changes into. You can optionally specify the schema for your target table. For SCD type 2 tables, when specifying the schema of the target table, you must also include the `__START_AT` and `__END_AT` columns with the same data type as the `sequence_by` field.

See [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>).
