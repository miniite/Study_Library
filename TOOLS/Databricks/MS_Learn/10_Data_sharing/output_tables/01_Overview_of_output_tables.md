---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/output_tables/01_Overview_of_output_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and work with output tables in Databricks Clean Rooms - Overview of output tables

[← overview](<_index.md>) · [Share output with all collaborators →](<02_Share_output_with_all_collaborator.md>) · section 1/3 of [Create and work with output tables in Databricks Clean Rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to create Clean Rooms notebooks that share output tables, and learn how to access output tables as a collaborator who runs such notebooks in a clean room. Clean Rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Output tables let you temporarily save the output of notebooks that are run in a clean room to an output catalog in your Unity Catalog metastore, where you can make the data available to members of your team who don't have the ability to run the notebooks themselves. You can also use Lakeflow Jobs to run notebooks and perform tasks on output tables. Combined with the Clean Room notebook task type and support for task values, output tables let you create complex workflows that depend on Clean room notebooks.

Output tables are read-only.

Only the specific principal (user, group, or service principal) who runs the notebook has default read access to the output table. There is no write access. A metastore admin can grant read access to other principals in their Azure Databricks account, using Unity Catalog privileges.

To make output available to all collaborators in the clean room instead, write to a shared output schema. See [Share output with all collaborators](#shared-output).

Output tables are stored for 30 days in the central clean room's default storage location and shared to the runner's metastore using OpenSharing. If you want to keep an output table for more than 30 days, you must copy it to local storage.

Each notebook run creates a new schema in the output catalog. New runs cannot append an existing output table.

Note

Collaborators in Databricks on all three clouds—AWS, Azure, and Google Cloud—can share notebooks that create output tables and can read output tables that are generated when they run shared notebooks.

## Create an output table

To create an output table, use the parameters `cr_output_catalog` and `cr_output_schema` in the three-part table namespace. Each run of the notebook produces a new schema.

In the following example, the notebook cell creates an output table called `overlapping_users` in the runner's output catalog that lists the users whose email address shows up in both the `collaborator.advertiser.profiles` and `creator.publisher.profiles` tables.

```sql
CREATE TABLE identifier(:cr_output_catalog || '.' || :cr_output_schema || '.overlapping_users') AS
SELECT collab_profiles.*
FROM collaborator.advertiser.profiles AS collab_profiles
JOIN creator.publisher.profiles AS creator_profiles
ON collab_profiles.email = creator_profiles.email
```
