---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/common_patterns/04_Consistent_hashing_deterministic_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Common patterns for row filtering and column masking - Consistent hashing (deterministic pseudonymization)

[← Prevent access until sensitive columns are tagged](<03_Prevent_access_until_sensitive_col.md>) · [Mask a column based on attributes of the querying user →](<05_Mask_a_column_based_on_attributes.md>) · section 4/8 of [Common patterns for row filtering and column masking](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Common patterns for ABAC row filtering and column masking: type-safe masks, VARIANT for multi-type masking, fallback rules, and UDF examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/common-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consistent hashing (also called deterministic pseudonymization) replaces sensitive data with a hashed value that is the same across multiple tables. Marking a function as `DETERMINISTIC` tells the engine that the function always returns the same result for the same input, which helps it optimize the query. See [Use deterministic, error-safe expressions](<../performance/_index.md>).

The following function consistently hashes a string value, and uses a `version` parameter to support key rotation. Increment the `version` number through the policy's `USING COLUMNS` clause to generate new hashes without breaking historical data that used the previous version. The function concatenates the original value with the version number before hashing, so the same input with the same version always produces the same hash.

```sql
CREATE FUNCTION pseudonymize(val STRING, version INT) RETURNS STRING
DETERMINISTIC
  RETURN SHA2(CONCAT(val, CAST(version AS STRING)), 256);
```
