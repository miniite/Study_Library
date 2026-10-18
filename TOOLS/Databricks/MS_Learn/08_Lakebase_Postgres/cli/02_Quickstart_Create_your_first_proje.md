---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/cli/02_Quickstart_Create_your_first_proje"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with the Databricks CLI for Lakebase - Quickstart: Create your first project

[← Prerequisites](<01_Prerequisites.md>) · [Manage branches →](<03_Manage_branches.md>) · section 2/7 of [Get started with the Databricks CLI for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Get started with the Databricks CLI to manage Lakebase Postgres projects, branches, and computes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to create a project with a branch and compute endpoint:

### 1. Create a project

Create a Lakebase project:

```bash
databricks postgres create-project my-project \
  --json '{
    "spec": {
      "display_name": "My Lakebase Project"
    }
  }'
```

This command creates a project and waits for it to complete. The project ID (`my-project`) becomes part of the resource name: `projects/my-project`. The project is created with a default production branch and a read-write compute endpoint, both with auto-generated IDs.

Optionally, export the project ID as a variable to use in subsequent commands:

```bash
export PROJECT_ID="my-project"
```

### 2. Get the branch ID

List the branches in your project to find the default branch ID:

```bash
databricks postgres list-branches projects/$PROJECT_ID
```

This returns information about all branches in the project. Look for the branch with `"default": true` in the status. Note the branch ID from the `name` field (for example, `production` for the default branch).

Optionally export the branch ID as a variable for use in subsequent commands:

```bash
export BRANCH_ID="production"
```

Replace `production` with your actual branch ID from the list output.

### 3. Get the endpoint ID

List the endpoints in your branch. The default branch automatically includes a read-write endpoint:

```bash
databricks postgres list-endpoints projects/$PROJECT_ID/branches/$BRANCH_ID
```

Note the endpoint ID from the `name` field (for example, `primary` for the default read-write endpoint). Optionally export it as a variable:

```bash
export ENDPOINT_ID="primary"
```

Replace `primary` with your actual endpoint ID from the list output.

### 4. Generate database credentials

Generate credentials to connect to your database:

```bash
databricks postgres generate-database-credential \
  projects/$PROJECT_ID/branches/$BRANCH_ID/endpoints/$ENDPOINT_ID
```

The command returns an OAuth token you can use with PostgreSQL clients like `psql` to access your data using your Databricks identity. For step-by-step instructions on connecting with psql, see [Connect with psql](<../connect_psql.md>). For more information about token expiration and authentication, see [Authentication](<../authentication/_index.md>).

## Manage projects

### List projects

List all projects in your workspace:

```bash
databricks postgres list-projects
```

The command returns each project's name, display name, current state, and timestamps.

### Get project details

Get detailed information about a project:

```bash
databricks postgres get-project projects/$PROJECT_ID
```

The command returns the project's display name, PostgreSQL version, owner, history retention period, branch size limits, storage size, and timestamps.
