---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/04_Review_query_suggestions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - Review query suggestions

[← Create a Genie Agent](<03_Create_a_Genie_Agent.md>) · [Manage data objects →](<05_Manage_data_objects.md>) · section 4/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To learn about your agent's data, Genie accesses information in your workspace to better understand relationships between tables and your business semantics. When you add data assets to an agent, Genie automatically searches for relevant popular workspace queries associated with those assets. Your user credentials are used to find relevant queries for which you have at least CAN VIEW permissions. If the search returns queries, a notification appears in the **Data** tab of the **Instructions** panel. Click **Review** to see the suggested queries.

For more information about query access permissions, see [Query ACLs](<../../26_Security_compliance/access_control/_index.md>).

![Review suggested queries notification.](<../../_media/review_suggested_queries_7807c2_058f9b.png>)

Use the **Review Suggested Queries** dialog to review, edit, accept, or reject the suggested queries. Other users with at least CAN EDIT access on the Genie Agent can review queries, provided they have at least CAN VIEW access on the query itself.

![Annotated review suggested queries dialog. The numbered sections explain how to work with the suggested queries.](<../../_media/annotated_query_review_a0ccd7_c765d0.png>)

1. The **Title** text is prepopulated with a question. Revise or edit the question by typing in the **Title** field.
2. The **Code** field contains the complete text of the suggested SQL query. This field is not editable. To view the full query, click **... more lines**.
3. If you have sufficient permissions on the query, you can click **SQL query** to open the query in the **Query history** UI. See [View query history](<../../09_Data_warehousing/query_history.md#view-history>).
4. After you determine whether the query is relevant for your agent, click **Accept** or **Reject** to add it to your agent or dismiss the suggestion accordingly.
5. Click the other suggestions to expand and review.

Accepted queries appear in the **SQL Queries** context for the agent. After they are added to the agent, the suggested queries and associated questions are fully editable. See  [Add example SQL queries and functions](<../tune_quality/_index.md>).

If no suggested queries are returned:

- You might not have sufficient access to relevant queries.
- There might be no relevant data. If queries have not run on your included tables, the search might not return results.
- Queries irrelevant to the Genie Agent are not considered. For example, queries that only perform basic write operations on the included assets are not considered relevant examples for Genie.
- Genie does not suggest queries on tables that are not added to the agent. If you've created joined tables or views specifically for the Genie Agent, but relevant Databricks SQL queries typically run against a different source table, Genie does not return those queries in the results.
