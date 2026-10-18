---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/common_patterns/07_Row_filtering_across_multiple_rela"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Common patterns for row filtering and column masking - Row filtering across multiple related columns

[← Restrict access for external agents acting on behalf of a user](<06_Restrict_access_for_external_agent.md>) · [Lookup tables in ABAC policy UDFs →](<08_Lookup_tables_in_ABAC_policy_UDFs.md>) · section 7/8 of [Common patterns for row filtering and column masking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Common patterns for ABAC row filtering and column masking: type-safe masks, VARIANT for multi-type masking, fallback rules, and UDF examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a table has multiple columns representing related attributes (for example, `ship_to_country` and `bill_to_country`), you can match them with separate tag conditions and pass both to a single UDF. This avoids creating separate policies for each column. A row filter policy can include up to six column expressions, and a column mask policy can include up to three column expressions in the `MATCH COLUMNS` clause (see [Policy quotas](<../requirements_2c7fc2/01_Compute_requirements.md#policy-quotas>)).

```sql
CREATE FUNCTION filter_by_countries(ship_country STRING, bill_country STRING, allowed STRING)
RETURNS BOOLEAN
DETERMINISTIC
  RETURN array_contains(split(allowed, ','), lower(ship_country))
      OR array_contains(split(allowed, ','), lower(bill_country));

CREATE POLICY regional_orders
ON SCHEMA prod.orders
ROW FILTER filter_by_countries
TO analysts
FOR TABLES
WHEN has_tag_value('sensitivity', 'high')
MATCH COLUMNS
  has_tag('ship_country') AS ship,
  has_tag('bill_country') AS bill
USING COLUMNS (ship, bill, 'us,ca,mx');
```

An analyst sees only orders where either the shipping or billing country is in their allowed list.
