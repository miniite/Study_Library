---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_profile/03_Performance_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query profile - Performance insights

[← View query profile details](<02_View_query_profile_details.md>) · [Access the query profile →](<04_Access_the_query_profile.md>) · section 3/4 of [Query profile](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use query profiles to troubleshoot poorly performing queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-profile); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When queries run, Azure Databricks might return performance insights that identify opportunities to improve query performance. The query profile surfaces insights in two places:

- The query details panel shows a summary of the most impactful insights, ranked by their projected effect on total task duration.
- The **Performance insights** tab in the detailed query profile shows the full detail for each insight.

For the list of supported insights and their meaning, see [Query performance insights](<../performance_insights/_index.md>).

### Optimize with Genie Code

When a query has insights that you can act on, select **Optimize** to open Genie Code. For an insight that requires a query change, Genie Code rewrites the query and presents the changes for your approval. For an insight that involves table or compute changes, Genie Code summarizes the recommended actions as plain-language text.

To learn more about working with Genie Code, see [Genie Code](<../../11_Genie/genie_code.md>).

## Share a query profile

To share a query profile with another user:

1. View [query history](<../query_history.md#view-query-history>).
2. Click the name of the query.
3. To share the query, you have two choices:
   - If the other user has the CAN MANAGE permission on the query, you can share the URL for the query profile with them. Click **Share**. The URL is copied to your clipboard.
   - Otherwise, if the other user does not have the CAN MANAGE permission or is not a member of the workspace, you can download the query profile as a JSON object. **Download**. The JSON file is downloaded to your local system.

## Import a query profile

To import the JSON for a query profile:

1. View [query history](<../query_history.md#view-query-history>).
2. Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) on the upper right, and select **Import query profile (JSON)**.
3. In the file browser, select the JSON file that was shared with you and click **Open**. The JSON file is uploaded and the query profile is displayed.

   When you import a query profile, it is dynamically loaded into your browser session and does not persist in your workspace. You need to re-import it each time you want to view it.
4. To close the imported query profile, click **X** at the top of the page.
