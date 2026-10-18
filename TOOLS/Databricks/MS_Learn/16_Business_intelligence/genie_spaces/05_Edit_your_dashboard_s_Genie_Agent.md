---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/genie_spaces/05_Edit_your_dashboard_s_Genie_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents with dashboards - Edit your dashboard's Genie Agent description

[← Permissions for Genie Agents](<04_Permissions_for_Genie_Agents.md>) · [Limitations →](<06_Limitations.md>) · section 5/6 of [Genie Agents with dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Genie Agents on AI/BI dashboards let viewers explore data in natural language and generate AI insights from charts. Learn how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces](https://learn.microsoft.com/en-us/azure/databricks/dashboards/genie-spaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks automatically generates a description based on your dashboard content. You can edit the description at any time.

To edit the description:

1. Open the Genie Agent.
2. Click **Configure**.
3. Click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) the edit icon next to **Description**.
4. Enter or edit the description and click **Save**.

### Incompatible SQL expressions

Linked Genie Agents cannot use datasets that contain the following SQL expressions:

- Identifier clause with a non-constant string, as in the following example.

  ```sql
  SELECT * FROM identifier(:param)
  ```
- Temporary views or functions in multi-statement datasets, as in the following example.

  ```sql
  CREATE OR REPLACE TEMPORARY VIEW taxis AS SELECT * FROM samples.nyctaxis.trips;

  SELECT * FROM taxis;
  ```
- Referencing a volume in the SQL that defines the dataset, as in the following example.

  ```sql
  SELECT * FROM csv.`/Volumes/catalog/schema/volume/my-data.csv`
  ```

Note

If only some datasets in your dashboard use unsupported expressions, Ask Genie uses the supported datasets and ignores the unsupported ones instead of failing. For example, if one dataset uses `IDENTIFIER()` or a UDF, Ask Genie still answers questions from the remaining supported datasets.

### OpenSharing

Datasets shared using [OpenSharing](<../../10_Data_sharing/data_sharing.md>) are not supported in Genie Agents that use embedded credentials (shared data permission). OpenSharing uses a credential system that is incompatible with Genie's credential delegation. To use these datasets with Genie, use viewer credentials instead of embedded credentials.
