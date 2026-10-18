---
id: "TOOLS/Databricks/MS_Learn/25_Administration/clean_rooms/03_Clean_room_asset_review_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clean room events system table reference - Clean room asset review events

[← Logged clean room events](<02_Logged_clean_room_events.md>) · [Sample queries →](<04_Sample_queries.md>) · section 3/4 of [Clean room events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - A reference guide for using the clean room system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The systems table records metadata about review actions such as approvals, rejections, and auto-approvals performed on individual clean room assets. The different review types return the following structs:

Approval:

```json
{
  "asset_name": "Market Analysis",
  "data_object_type": "NOTEBOOK_FILE",
  "notebook_metadata": {
    "etag": "f2429adc02d548bacc11db6c8891ec2548d38b4798a80810fbc8be784af22931"
  },
  "review_state": "APPROVED",
  "review_subreason": null,
  "auto_approval_rule_id": null
}
```

Rejection:

```json
{
  "asset_name": "Market Analysis",
  "data_object_type": "NOTEBOOK_FILE",
  "notebook_metadata": {
    "etag": "f2429adc02d548bacc11db6c8891ec2548d38b4798a80810fbc8be784af22931"
  },
  "review_state": "REJECTED",
  "review_subreason": null,
  "auto_approval_rule_id": null
}
```

Auto-approval:

```json
{
  "asset_name": "Market Analysis",
  "data_object_type": "NOTEBOOK_FILE",
  "notebook_metadata": {
    "etag": "f2429adc02d548bacc11db6c8891ec2548d38b4798a80810fbc8be784af22931"
  },
  "review_state": "APPROVED",
  "review_subreason": "AUTO_APPROVED",
  "auto_approval_rule_id": "d0ec563f-6d58-4f38-99c0-376b779e3747"
}
```

## Monitor clean room billable usage

To learn more about clean room usage and costs, you can join this table with the `billing.usage` table using the `central_clean_room_id` column. In the `billing.usage` table, clean room usage is attributed using the `usage_metadata.central_clean_room_id` key.
