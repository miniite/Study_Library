---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/output_tables/02_Share_output_with_all_collaborator"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and work with output tables in Databricks Clean Rooms - Share output with all collaborators

[← Overview of output tables](<01_Overview_of_output_tables.md>) · [Read an output table →](<03_Read_an_output_table.md>) · section 2/3 of [Create and work with output tables in Databricks Clean Rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to create Clean Rooms notebooks that share output tables, and learn how to access output tables as a collaborator who runs such notebooks in a clean room. Clean Rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, an output table is accessible only to the collaborator who runs the notebook, and only after the run completes successfully. With shared output, a notebook run can also write to a *shared output schema* that every collaborator can read immediately, even before the run finishes.

A single notebook run can write to both schemas:

- Use `cr_output_schema` to write tables that only the runner can read.
- Use `cr_shared_output_schema` to write tables that all collaborators can read.

### Prerequisites

- On accounts on the Enterprise pricing tier, and on the Premium tier on Azure, shared output is turned off by default. An account admin can turn on **Clean Room Shared Output** on the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).
- All collaborators must have the same shared output setting. If shared output is turned on in some collaborators' accounts and turned off in others, clean room creation fails until every collaborator has the same setting.
- The creator must create a new clean room with **Shared Output** enabled. Shared output is set when the clean room is created and cannot be changed afterward. The clean room detail page shows **Output Enabled** when shared output is on.
- Create the output catalog immediately after you create the clean room. See [Requirements](#requirements). If you create the output catalog after a run, collaborators might not have the permissions they need on the shared output schema. The clean room owner must grant them the permissions afterward.

### Write to the shared output schema

In a notebook, use the `cr_shared_output_schema` parameter in the three-part table namespace. The following example writes results that all collaborators can read:

```sql
CREATE TABLE identifier(:cr_output_catalog || '.' || :cr_shared_output_schema || '.audience_overlap') AS
SELECT creator_profiles.segment_id, COUNT(DISTINCT collab_profiles.email) AS overlap_count
FROM collaborator.advertiser.profiles AS collab_profiles
JOIN creator.publisher.profiles AS creator_profiles
ON collab_profiles.email = creator_profiles.email
GROUP BY creator_profiles.segment_id
```

Tables in the shared output schema are available to all collaborators as soon as they are created, even before the run finishes. Tables that you write to the runner-only `cr_output_schema` remain available only to the runner, and only after the run completes successfully.

For JAR analyses, Clean Rooms automatically injects the shared output schema as a `--cr_shared_output_schema <value>` parameter that your JAR can reference. See [Run JAR workloads in Azure Databricks clean rooms](<../clean_room_jar_task.md>).

The shared output schema is automatically deleted after 30 days.
