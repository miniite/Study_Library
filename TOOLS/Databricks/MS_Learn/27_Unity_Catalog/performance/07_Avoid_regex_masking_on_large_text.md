---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/performance/07_Avoid_regex_masking_on_large_text"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance considerations for row filter and column mask policies - Avoid regex masking on large text fields

[← Understand predicate pushdown on protected tables](<06_Understand_predicate_pushdown_on_p.md>) · [Test UDF performance →](<08_Test_UDF_performance.md>) · section 7/8 of [Performance considerations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Performance considerations for ABAC row filter and column mask policies: UDF design, predicate pushdown, lookup tables, Python UDFs, and query plan analysis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using `regexp_replace` inside a column mask to redact elements within a serialized document (XML or JSON stored as a STRING column) is expensive. `regexp_replace` walks the full string for every row. The optimizer treats the STRING column as an opaque value and can't prune unused portions of the document. The engine reads and rewrites the entire payload even when the query only needs a few fields.

```sql
-- Expensive: regex masking on serialized XML
CREATE FUNCTION mask_xml_pii(raw_xml STRING)
RETURNS STRING
RETURN CASE
  WHEN is_account_group_member('sensitive_data_viewers') THEN raw_xml
  ELSE regexp_replace(raw_xml, '<SSN>[^<]*</SSN>', '<SSN>***</SSN>')
END;
```

Instead, materialize the sensitive fields into typed columns in a separate table, then apply column masks to those scalar columns. The mask function then operates on a single small value per row rather than the entire serialized document.

```sql
-- Source table stores raw XML as STRING
-- Example XML: <person><SSN>123-45-6789</SSN><name>Alice</name><dob>1990-01-01</dob></person>

-- Recommended: extract fields into a table, then mask scalar values
CREATE TABLE person_data AS
SELECT
  id,
  xpath_string(raw_xml, 'person/SSN') AS ssn,
  xpath_string(raw_xml, 'person/name') AS name,
  xpath_string(raw_xml, 'person/dob') AS date_of_birth,
  raw_xml
FROM raw_records;

-- Simple scalar mask, applied to each extracted column
CREATE FUNCTION redact(val STRING) RETURNS STRING
RETURN CASE
  WHEN is_account_group_member('sensitive_data_viewers') THEN val
  ELSE '***'
END;
```

If you can store the data as a struct column instead of XML, use the VARIANT flexible masking pattern to redact individual fields within the struct. See [Mask STRUCT, ARRAY, and MAP columns](<../common_patterns/_index.md>).
