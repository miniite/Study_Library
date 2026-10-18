---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc_advanced/05_Bitemporal_AUTO_CDC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced AUTO CDC topics - Bitemporal AUTO CDC

[← Apply partial updates](<04_Apply_partial_updates.md>) · [What data objects are used for CDC processing in a pipeline? →](<06_What_data_objects_are_used_for_CDC.md>) · section 5/6 of [Advanced AUTO CDC topics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Advanced AUTO CDC topics in Lakeflow pipelines, including editing and reading CDC-produced data, and understanding advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Bitemporal AUTO CDC is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

SCD Type 1 and Type 2 are unitemporal: they track changes across a single time dimension. Bitemporal extends SCD Type 2 history to track changes across two time dimensions and distinguish between two perspectives:

- **Business time**: when the event actually happened.
- **System time**: when the system recorded or ingested the event.

Like SCD Type 2, bitemporal preserves a full history of records. It adds a second timeline so you can reconstruct both what the data showed and what the system believed at any point in the past.

For example, a hedge fund ingests stock data from a source system. Acme Corp's stock price changes on January 1, but the fund does not ingest that update until January 5. Bitemporal AUTO CDC lets the fund answer two distinct questions: what Acme Corp's actual stock price was on January 1 (business time), and what price the system believed when the fund made trading decisions on January 3 (system time). The ability to distinguish between these timelines is useful for auditing, regulatory reporting, and financial decision-making.

To enable bitemporal processing, set `STORED AS BITEMPORAL` (SQL) or `stored_as_scd_type="bitemporal"` (Python), use `SEQUENCE BY` for the business time column, and use `SYSTEM SEQUENCE BY` for the system time column. The target table adds `__SYSTEM_START_AT` and `__SYSTEM_END_AT` columns alongside the SCD Type 2 `__START_AT` and `__END_AT` columns. For syntax details, see [AUTO CDC INTO (pipelines)](<../ldp_sql_ref_apply_changes_into/_index.md>) or [create\_auto\_cdc\_flow](<../ldp_python_ref_apply_changes/_index.md>).

### Bitemporal AUTO CDC examples

The following example creates a bitemporal target table from a small set of synthetic CDC events. The `bt` column has the business time and the `st` column has the system time.

#### Python

```python
from pyspark import pipelines as dp

# Source: synthetic CDC events
dp.create_streaming_table(name="cdc_source")

@dp.append_flow(target="cdc_source", once=True)
def load_cdc_source():
  return spark.createDataFrame(
    [
      (1, "x10", "y10", 10, 100),
      (1, "x20", "y20", 20, 200)
    ],
    schema="id INT, x STRING, y STRING, bt INT, st INT",
  )

# Target: bitemporal table
dp.create_streaming_table(name="target_bitemporal")

dp.create_auto_cdc_flow(
  target = "target_bitemporal",
  source = "cdc_source",
  keys = ["id"],
  sequence_by = "bt",
  system_sequence_by = "st",
  stored_as_scd_type = "bitemporal"
)
```

#### SQL

```sql
-- Source: synthetic CDC events
CREATE OR REFRESH STREAMING TABLE cdc_source_sql;

CREATE FLOW cdc_source_sql AS INSERT INTO ONCE
  cdc_source_sql BY NAME
SELECT * FROM VALUES
  (1, 'x10', 'y10', 10, 100),
  (1, 'x20', 'y20', 20, 200)
  AS t(id, x, y, bt, st);

-- Target: bitemporal table
CREATE OR REFRESH STREAMING TABLE target_bitemporal_sql;

CREATE FLOW target_bitemporal_sql AS AUTO CDC INTO
  target_bitemporal_sql
FROM
  stream(cdc_source_sql)
KEYS
  (id)
SEQUENCE BY
  bt
SYSTEM SEQUENCE BY
  st
STORED AS
  BITEMPORAL;
```

The following sequence of changes shows how a bitemporal table records an insert, an update, an out-of-order update, and a delete for a single company. The sequencing column generates the `__START_AT` and `__END_AT` (business time) columns, and the system sequencing column generates the `__SYSTEM_START_AT` and `__SYSTEM_END_AT` (system time) columns:

| Column | Description |
| --- | --- |
| `__START_AT` | The business time at which this row became valid. |
| `__END_AT` | The business time at which this row's validity ends. `null` if valid indefinitely. |
| `__SYSTEM_START_AT` | The system time at which this row's data and business time interval are known to be true. |
| `__SYSTEM_END_AT` | The system time at which this row's data and business time interval are known to be invalidated. `null` if known to be true indefinitely. |

The system handles events that arrive in any order across both timelines. When an event arrives with an earlier business time or system time than events already processed, the system corrects the affected history rather than appending only to the end.

**Change 1: Insert**

Company A is added at 7/18/2025 10:01:00 (business time) but is not ingested until 10:05:00 (system time).

Input:

| CompanyId | Data Point | Sequencing | System Sequencing | Operation |
| --- | --- | --- | --- | --- |
| A | XFv1 | 7/18/2025 10:01:00 | 7/18/2025 10:05:00 | `INSERT` |

Output:

| CompanyId | Data Point | \_\_START\_AT | \_\_END\_AT | \_\_SYSTEM\_START\_AT | \_\_SYSTEM\_END\_AT |
| --- | --- | --- | --- | --- | --- |
| A | XFv1 | 7/18/2025 10:01:00 | NULL | 7/18/2025 10:05:00 | NULL |

XFv1 is valid starting at 10:01:00 with no known end. The system learned of this fact at system time 10:05:00, with no known end.

**Change 2: Update**

Company A is updated at 7/18/2025 12:15:43 (business time), and the system consumes the event at 12:20:00 (system time). The system preserves both what it believed before the update was known and the corrected business history after the update is ingested.

Input:

| CompanyId | Data Point | Sequencing | System Sequencing | Operation |
| --- | --- | --- | --- | --- |
| A | XFv2 | 7/18/2025 12:15:43 | 7/18/2025 12:20:00 | `UPDATE` |

Output:

| CompanyId | Data Point | \_\_START\_AT | \_\_END\_AT | \_\_SYSTEM\_START\_AT | \_\_SYSTEM\_END\_AT |
| --- | --- | --- | --- | --- | --- |
| A | XFv1 | 7/18/2025 10:01:00 | NULL | 7/18/2025 10:05:00 | 7/18/2025 12:20:00 |
| A | XFv1 | 7/18/2025 10:01:00 | 7/18/2025 12:15:43 | 7/18/2025 12:20:00 | NULL |
| A | XFv2 | 7/18/2025 12:15:43 | NULL | 7/18/2025 12:20:00 | NULL |

XFv1 was believed valid from 10:01:00 with no known end, and the system held that belief from 10:05:00 until 12:20:00. XFv1 is now known to be valid only until 12:15:43, a corrected history effective from system time 12:20:00 with no known end. XFv2 is valid starting at 12:15:43 with no known end, and was learned at system time 12:20:00.

**Change 3: Out-of-order update**

An out-of-order update arrives indicating that Company A was actually updated at 7/18/2025 12:05:00 (business time), but it is not ingested until 12:25:00 (system time). When an update arrives later in system time but with a preceding business time, the system corrects the historical business time and preserves both what it believed before the out-of-order update and the corrected history.

Input:

| CompanyId | Data Point | Sequencing | System Sequencing | Operation |
| --- | --- | --- | --- | --- |
| A | XFv3 | 7/18/2025 12:05:00 | 7/18/2025 12:25:00 | `UPDATE` |

Output:

| CompanyId | Data Point | \_\_START\_AT | \_\_END\_AT | \_\_SYSTEM\_START\_AT | \_\_SYSTEM\_END\_AT |
| --- | --- | --- | --- | --- | --- |
| A | XFv1 | 7/18/2025 10:01:00 | NULL | 7/18/2025 10:05:00 | 7/18/2025 12:20:00 |
| A | XFv1 | 7/18/2025 10:01:00 | 7/18/2025 12:15:43 | 7/18/2025 12:20:00 | 7/18/2025 12:25:00 |
| A | XFv1 | 7/18/2025 10:01:00 | 7/18/2025 12:05:00 | 7/18/2025 12:25:00 | NULL |
| A | XFv3 | 7/18/2025 12:05:00 | 7/18/2025 12:15:43 | 7/18/2025 12:25:00 | NULL |
| A | XFv2 | 7/18/2025 12:15:43 | NULL | 7/18/2025 12:20:00 | NULL |

XFv1 was believed valid from 10:01:00 to 12:15:43, and that belief is now valid in system time up to 12:25:00. The new update corrects XFv1's business validity to end at 12:05:00, a corrected history effective from system time 12:25:00. XFv3 is now known to be valid from 12:05:00 until 12:15:43, a belief valid in system time from 12:25:00 with no known end.

**Change 4: Delete**

Company A is deleted at 7/18/2025 12:30:00, and the system consumes the event at 12:30:00. Because a delete operation represents the end of the entity's business existence, the system creates no replacement row. XFv2 appears in two rows, preserving a complete audit trail of both when the company ceased to exist and when the system learned of the deletion.

Input:

| CompanyId | Data Point | Sequencing | System Sequencing | Operation |
| --- | --- | --- | --- | --- |
| A | XFv2 | 7/18/2025 12:30:00 | 7/18/2025 12:30:00 | `DELETE` |

Output:

| CompanyId | Data Point | \_\_START\_AT | \_\_END\_AT | \_\_SYSTEM\_START\_AT | \_\_SYSTEM\_END\_AT |
| --- | --- | --- | --- | --- | --- |
| A | XFv1 | 7/18/2025 10:01:00 | NULL | 7/18/2025 10:05:00 | 7/18/2025 12:20:00 |
| A | XFv1 | 7/18/2025 10:01:00 | 7/18/2025 12:15:43 | 7/18/2025 12:20:00 | 7/18/2025 12:25:00 |
| A | XFv1 | 7/18/2025 10:01:00 | 7/18/2025 12:05:00 | 7/18/2025 12:25:00 | NULL |
| A | XFv3 | 7/18/2025 12:05:00 | 7/18/2025 12:15:43 | 7/18/2025 12:25:00 | NULL |
| A | XFv2 | 7/18/2025 12:15:43 | NULL | 7/18/2025 12:20:00 | 7/18/2025 12:30:00 |
| A | XFv2 | 7/18/2025 12:15:43 | 7/18/2025 12:30:00 | 7/18/2025 12:30:00 | NULL |

XFv2 was valid from 12:15:43 with no known end, and the system held that belief from 12:20:00 to 12:30:00. After the delete is ingested, XFv2 is known to be valid only until 12:30:00, a corrected history effective from system time 12:30:00.
