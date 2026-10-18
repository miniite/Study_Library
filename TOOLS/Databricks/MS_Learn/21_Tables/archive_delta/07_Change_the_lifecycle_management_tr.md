---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta/07_Change_the_lifecycle_management_tr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks - Change the lifecycle management transition rule

[← Limitations](<06_Limitations.md>) · [overview ↑](<_index.md>) · section 7/7 of [Archival support in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you change the time interval for your cloud lifecycle management transition rule, you must update the property `delta.timeUntilArchived` to the same interval.

If the time interval before archival is shortened (less time since file creation), archival support for the Delta Lake table continues functioning normally after the table property is updated.

### Extend the lifecycle management transition rule

If the time interval before archival is extended (to add more time before archival is triggered), updating the property `delta.timeUntilArchived` to the new value can lead to errors. Cloud providers do not automatically restore files from archived storage when data retention policies are changed. This means that files previously eligible for archival but now not considered eligible for archival are still archived.

Important

To avoid errors, never set the property `delta.timeUntilArchived` to a value greater than the actual age of the most recently archived data.

Consider a scenario in which the time interval for archival is changed from 60 days to 90 days:

1. All records between 60 and 90 days old are archived when the policy changes.
2. For 30 days, no new files are archived (the oldest non-archived files are 60 days old when the policy is extended).
3. After 30 days, the lifecycle policy correctly describes all archived data.

The `delta.timeUntilArchived` setting tracks the set time interval against the file creation time recorded by the Delta transaction log. It does not have explicit knowledge of the underlying policy. During the lag period between the old archival threshold and the new archival threshold, you can take one of these approaches to avoid querying archived files:

1. You can leave the setting `delta.timeUntilArchived` with the old threshold until enough time has passed for all files to be archived.
   - Following the example above, each day for the first 30 days, another day's worth of data would be considered archived by Azure Databricks but still needs to be archived by the cloud provider. This does not result in an error but ignores some data files that could be queried.
   - After 30 days, update the `delta.timeUntilArchived` to `90 days`.
2. You can update the setting `delta.timeUntilArchived` each day to reflect the current interval during the lag period.
   - While the cloud policy is set to 90 days, the actual age of archived data changes in real-time. For example, after 7 days, setting `delta.timeUntilArchived` to `67 days` accurately reflects the age of all archived data files.
   - This approach is only necessary if you must access all data in hot tiers.

Note

Updating the value for `delta.timeUntilArchived` does not change which data is archived. It only changes which data Azure Databricks treats as if it were archived.
