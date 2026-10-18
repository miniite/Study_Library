---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/02_Ask_Genie_is_not_available_in_exte"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - Ask Genie is not available in external embedding

[← How embedding for external users works](<01_How_embedding_for_external_users_w.md>) · [Setup overview →](<03_Setup_overview.md>) · section 2/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Ask Genie** button is not supported in embedding for external users. If you want to provide natural language data querying capabilities to external users, use the [Genie Conversation API](<../../11_Genie/conversation_api/_index.md>) instead. The Conversation API lets you integrate Genie functionality into your application programmatically, independent of dashboard embedding.

For dashboards embedded with basic embedding, Ask Genie is available. See [Ask Genie in embedded dashboards](<../basic/_index.md>).

### Securely present dashboards to individual users

Configure your application server to generate a unique user-scoped token for each user based on their `external_viewer_id`. This enables you to track dashboard views and usage through audit logs. The `external_viewer_id` is paired with an `external_value`, which acts as a global variable that can be inserted into SQL queries used in dashboard datasets. This enables you to filter the data displayed on the dashboard for each user.

`external_viewer_id` is passed to your dashboard audit logs and must not include personally identifiable information. This value should also be unique per user.

`external_value` is used in query processing and *can* include personally identifiable information.

Note

The combined size of `external_viewer_id` and `external_value` must not exceed 1 KB.

The following example demonstrates how to use the external value as a filter in dataset queries:

```sql
SELECT *
FROM sales
WHERE region = __aibi_external_value
```
