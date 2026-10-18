---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/cli/03_Manage_branches"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with the Databricks CLI for Lakebase - Manage branches

[← Quickstart: Create your first project](<02_Quickstart_Create_your_first_proje.md>) · [Manage computes →](<04_Manage_computes.md>) · section 3/7 of [Get started with the Databricks CLI for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Get started with the Databricks CLI to manage Lakebase Postgres projects, branches, and computes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Get branch details

Get detailed information about a branch:

```bash
databricks postgres get-branch projects/$PROJECT_ID/branches/$BRANCH_ID
```

The command returns the branch's current state, protection status, logical size, source branch details (if applicable), and timestamps.

### Create a feature branch

Create a new branch based on an existing branch to test changes. When you specify a `source_branch`, the new branch will have the same schema and data as the source branch at the time of creation. Replace the project and branch IDs with your actual values:

```bash
databricks postgres create-branch \
  projects/my-project \
  feature \
  --json '{
    "spec": {
      "source_branch": "projects/my-project/branches/production",
      "no_expiry": true
    }
  }'
```

Note

When creating a branch, you must specify an expiration policy. Use `no_expiry: true` to create a permanent branch.

To use shell variables inside the JSON spec (like `$PROJECT_ID` or `$BRANCH_ID`), use double quotes for the `--json` value and escape the internal quotes.

Lakebase automatically creates the feature branch with a primary read-write compute endpoint. After you finish development and testing on the feature branch, you can delete it:

```bash
databricks postgres delete-branch projects/$PROJECT_ID/branches/feature
```

Note

Delete commands return immediately, but the actual deletion might take time to complete. You can verify deletion by running the corresponding get resource command, which returns an error after the resource is fully deleted.

### Update branch protection

Update a resource using the update mask pattern. The update mask specifies which fields to update:

```bash
databricks postgres update-branch \
  projects/$PROJECT_ID/branches/$BRANCH_ID \
  spec.is_protected \
  --json '{
    "spec": {
      "is_protected": true
    }
  }'
```

This example sets `spec.is_protected` to `true`, making the branch protected. The update mask (`spec.is_protected`) tells the API which field to update. The command returns the updated resource showing the new value and an updated `update_time` timestamp.
