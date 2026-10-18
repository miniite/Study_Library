---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/secure_by_default/01_Prerequisites_Scenario"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure new tables by default with control tags - Prerequisites + Scenario

[← overview](<_index.md>) · [Step 4: Create the pending review policy →](<02_Step_4_Create_the_pending_review_p.md>) · section 1/5 of [Secure new tables by default with control tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Tutorial: automatically lock down new tables using schema-level control tags and ABAC policies, then release data column-by-column after a data steward review.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/secure-by-default); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Databricks Runtime 16.4 or above, or serverless compute.
- Account admin or workspace admin permissions (to create governed tags and enable Data Classification).
- `MANAGE` permission on the target catalog or schema.
- `EXECUTE` on the UDFs.
- A SQL notebook or query editor.

Your organization regularly adds new tables to a Unity Catalog schema from acquisitions, partner integrations, or new product features. By default, any user with `SELECT` on the schema can immediately query new tables, including columns that might contain unclassified PII.

The control tag pattern addresses this: a schema-level `review_status = pending` tag causes every new table in the schema to be fully masked by default. Data Classification scans the table in the background and applies `class.*` tags to detected sensitive columns. After a data steward reviews the classifications and corrects any false positives, they flip `review_status` to `reviewed` at the table level. This overrides the inherited schema tag, and a second policy takes over: masking only the `class.*`-tagged columns while leaving non-sensitive columns accessible.

## Step 1: Enable Data Classification on the catalog

Data Classification scans tables in the background and applies `class.*` system governed tags such as `class.name`, `class.email_address`, and `class.us_ssn`. No custom tags are required for column-level detection.

1. In Catalog Explorer, select your catalog and go to the **Details** tab.
2. Next to **Data Classification**, click **Enable**.
3. Optionally choose which schemas to include.

Automatic tagging is enabled later, from the Data Classification results page after reviewing initial detections (Step 6).

For full details, see [Data Classification](<../data_classification/_index.md>).

## Step 2: Create the `review_status` governed tag

Create the following governed tag in the Catalog Explorer UI (**Catalog** > **Govern** > **Governed Tags** > **Create governed tag**):

| Tag key | Allowed values |
| --- | --- |
| `review_status` | `pending`, `reviewed` |

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.

## Step 3: Build the schema and apply the control tag

Create a schema and set the control tag to `pending`. Every table created in this schema inherits this tag automatically.

```sql
CREATE CATALOG IF NOT EXISTS abac_tutorial;
USE CATALOG abac_tutorial;

CREATE SCHEMA IF NOT EXISTS secure_default;

ALTER SCHEMA abac_tutorial.secure_default
  SET TAGS ('review_status' = 'pending');
```
