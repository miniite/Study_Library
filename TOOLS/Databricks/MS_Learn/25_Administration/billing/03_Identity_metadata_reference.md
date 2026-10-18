---
id: "TOOLS/Databricks/MS_Learn/25_Administration/billing/03_Identity_metadata_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Billable usage system table reference - Identity metadata reference

[← Usage metadata reference](<02_Usage_metadata_reference.md>) · [Record type reference →](<04_Record_type_reference.md>) · section 3/6 of [Billable usage system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how the billable usage system table works so you can query and monitor usage in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `identity_metadata` column provides more information about the identities involved in the usage.

- The `run_as` field logs who ran the workload. See the table that follows to learn how this value is populated for each workload type.
- The `owned_by` field only applies to SQL warehouse usage and logs the user or service principal who owns the SQL warehouse responsible for the usage.

- The `created_by` field applies to Databricks Apps, [Knowledge Assistant](<../../13_Develop_agents/knowledge_assistant/_index.md>), and [Supervisor Agent](<../../13_Develop_agents/multi_agent_supervisor/_index.md>). The field logs the email of the user who created the app or agent.

### run\_as identities

The identity recorded in `identity_metadata.run_as` depends on the product associated with the usage. Reference the following table for the `identity_metadata.run_as` behavior:

| Workload type | Identity of `run_as` |
| --- | --- |
| Jobs compute | The user or service principal defined in the `run_as` setting. By default, jobs run as the identity of the job owner, but admins can change this to be another user or service principal. |
| Serverless compute for jobs | The user or service principal defined in the `run_as` setting. By default, jobs run as the identity of the job owner, but admins can change this to be another user or service principal. |
| Serverless compute for notebooks | The user who ran the notebook commands (specifically, the user who created the notebook session). For shared notebooks, this includes usage by other users sharing the same notebook session. |
| All-purpose compute | The identity that created the compute resource. This is not necessarily the compute owner. To attribute usage to the owner, join to `system.compute.clusters.owned_by` using `usage_metadata.cluster_id`. |
| Lakeflow pipelines | The user or service principal whose permissions are used to run the pipeline. This can be changed by transferring the pipeline's ownership. |
| Foundation Model Fine-tuning | The user or service principal that initiated the fine-tuning training run. |
| Predictive optimization | The Databricks-owned service principal that runs predictive optimization operations. |
| Data quality monitoring | The user who created the profile. |
