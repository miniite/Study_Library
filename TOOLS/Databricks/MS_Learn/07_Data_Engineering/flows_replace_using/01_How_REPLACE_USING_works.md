---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_using/01_How_REPLACE_USING_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Partial snapshot replacement with REPLACE USING flows - How REPLACE USING works

[← overview](<_index.md>) · [When to use REPLACE USING flows →](<02_When_to_use_REPLACE_USING_flows.md>) · section 1/4 of [Partial snapshot replacement with REPLACE USING flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use REPLACE USING flows in Lakeflow pipelines to replace all rows matching key columns from a stream of partial snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-using); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider an events table that holds click and conversion events for two regions, sequenced by `seq`:

| region\_id | device\_type | event\_type | seq |
| --- | --- | --- | --- |
| 1 | iOS | click | 1 |
| 1 | Android | conversion | 1 |
| 2 | iOS | click | 1 |
| 2 | desktop | click | 1 |

A `REPLACE USING (region_id) SEQUENCE BY seq` flow receives these updates for regions 1 and 3. Region 2 has no updates:

| region\_id | device\_type | event\_type | seq |
| --- | --- | --- | --- |
| 1 | iOS | click | 2 |
| 1 | Android | conversion | 2 |
| 1 | desktop | click | 2 |
| 3 | iOS | click | 1 |
| 3 | desktop | click | 2 |

The target becomes:

| region\_id | device\_type | event\_type | seq | Outcome |
| --- | --- | --- | --- | --- |
| 1 | iOS | click | 2 | Replaced, because seq 2 is greater than seq 1 |
| 1 | Android | conversion | 2 | Replaced, because seq 2 is greater than seq 1 |
| 1 | desktop | click | 2 | Replaced, because seq 2 is greater than seq 1 |
| 2 | iOS | click | 1 | Untouched, because the key isn't present in this update |
| 2 | desktop | click | 1 | Untouched, because the key isn't present in this update |
| 3 | desktop | click | 2 | Added. The seq 1 row for region 3 isn't added, because only the highest sequence for a key is applied. |

## Requirements

REPLACE USING flows have the following requirements:

- REPLACE USING flows run on Databricks Runtime 18.2 and above, on classic or serverless compute. Databricks recommends Unity Catalog.
- The source must be a streaming source. REPLACE USING rejects a non-streaming source.
- You must specify at least one key column and exactly one `SEQUENCE BY` column. Key columns can't be repeated, and their types must be sortable. Atomic types, such as integers, strings, and dates, can be keys. `MAP` and `VARIANT` can't be keys.
