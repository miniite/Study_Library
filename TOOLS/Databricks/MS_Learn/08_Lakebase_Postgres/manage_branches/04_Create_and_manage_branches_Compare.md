---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/04_Create_and_manage_branches_Compare"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Create and manage branches - Compare branch schemas

[← Create and manage branches - View branches](<03_Create_and_manage_branches_View_br.md>) · [Create and manage branches - Update branch settings →](<05_Create_and_manage_branches_Update.md>) · section 4/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Review schema differences between a child branch and its parent branch before merging changes. Schema diff shows a side-by-side SQL DDL comparison that highlights added, removed, or modified database objects such as tables, columns, indexes, and constraints.

To compare schemas between branches:

1. Navigate to a child branch overview page in the Lakebase App.
2. In the **Parent branch** section, click **Schema diff**.
3. In the Schema Diff dialog:
   - **Base**: Select the base branch for comparison (defaults to parent branch).
   - **Database**: Select the database to compare.
   - **Compare**: Select the branch to compare against base (defaults to current child branch).
4. Click **Compare**.

#### Understand the diff results

When schemas differ, the diff view displays a side-by-side comparison of SQL DDL statements:

![Schema diff showing differences between branches with color-coded SQL DDL changes](<../../_media/schema_diff_altered_93c996_6c0c33.png>)

Red lines show what was removed or changed from the base branch, green lines show what was added or changed in the compare branch. The diff captures changes to table definitions, columns, constraints, indexes, and other database objects.

If no differences exist between the selected branches, you see a success message confirming the schemas are in sync:

![Schema diff showing schemas are in sync](<../../_media/schema_diff_same_800a78_7963b8.png>)

Use schema diff for pre-merge validation, development tracking, drift detection, and change documentation. To see schema diff in a complete development workflow, see [Tutorial: Branch-based development workflow](<../dev_workflow_tutorial.md>).

Note

Schema diff compares database schema (DDL) only, not data content. Comparison uses the latest available data (head) from both branches.
