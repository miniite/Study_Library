---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/file_arrival_triggers/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when new files arrive - Requirements

[← How file arrival triggers work](<01_How_file_arrival_triggers_work.md>) · [Add a file arrival trigger →](<03_Add_a_file_arrival_trigger.md>) · section 2/6 of [Trigger jobs when new files arrive](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Trigger a Lakeflow Job run when new files arrive in a Unity Catalog external location or volume, useful when data arrives on an irregular schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are required to use file arrival triggers:

- The workspace must have [Unity Catalog enabled](<../../27_Unity_Catalog/enable_workspaces.md>).
- You must use a storage location that is either a volume or an external location configured in Unity Catalog. See [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>) and [Overview of external locations](<../../06_Data_guides/cloud_storage/_index.md>).

  Databricks recommends that you [enable the external location for managed file events](<../../06_Data_guides/manage_external_locations/_index.md>). Volumes on these external locations get file event support by default. To enable file events, you must be the external location owner or have the `MANAGE` privilege on the external location. For information about the advantages of file events, see  [File arrival triggers with file events](#differences).
- You must have `READ` permission on the storage location and CAN MANAGE permissions on the job. For more information about job permissions, see [Job ACLs](<../../26_Security_compliance/access_control/_index.md>).
