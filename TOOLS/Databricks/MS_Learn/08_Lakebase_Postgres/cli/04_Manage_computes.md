---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/cli/04_Manage_computes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with the Databricks CLI for Lakebase - Manage computes

[← Manage branches](<03_Manage_branches.md>) · [Managing roles →](<05_Managing_roles.md>) · section 4/7 of [Get started with the Databricks CLI for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Get started with the Databricks CLI to manage Lakebase Postgres projects, branches, and computes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Get compute details

Get detailed information about an endpoint:

```bash
databricks postgres get-endpoint projects/$PROJECT_ID/branches/$BRANCH_ID/endpoints/$ENDPOINT_ID
```

The command returns the endpoint type, autoscaling settings, current state, connection host, suspend timeout, and timestamps.

### Scale reads with read replicas

Add read replicas to handle increased read traffic. The following example adds a read replica to the default production branch:

```bash
databricks postgres create-endpoint \
  projects/$PROJECT_ID/branches/$BRANCH_ID \
  read-replica-1 \
  --json '{
    "spec": {
      "endpoint_type": "ENDPOINT_TYPE_READ_ONLY",
      "autoscaling_limit_min_cu": 0.5,
      "autoscaling_limit_max_cu": 4.0
    }
  }'
```

You can create multiple read replicas with different endpoint IDs (`read-replica-1`, `read-replica-2`, etc.) to distribute read workloads.

### Update autoscaling limits

To update multiple fields, use a comma-separated list:

```bash
databricks postgres update-endpoint \
  projects/$PROJECT_ID/branches/$BRANCH_ID/endpoints/$ENDPOINT_ID \
  "spec.autoscaling_limit_min_cu,spec.autoscaling_limit_max_cu" \
  --json '{
    "spec": {
      "autoscaling_limit_min_cu": 1.0,
      "autoscaling_limit_max_cu": 8.0
    }
  }'
```

### Configure scale to zero

To configure scale to zero, include `spec.suspension` in the update mask. Set `suspend_timeout_duration` (60s–604800s) to define the inactivity timeout, or `no_suspension: true` to disable it. Don't set both. Setting `no_suspension: false` is invalid and returns an error. By default, the `production` branch has scale to zero enabled with a 24-hour timeout.

```bash
# Disable scale to zero (compute stays active indefinitely)
databricks postgres update-endpoint \
  projects/$PROJECT_ID/branches/$BRANCH_ID/endpoints/$ENDPOINT_ID \
  spec.suspension \
  --json '{
    "spec": {
      "no_suspension": true
    }
  }'

# Enable scale to zero with a 5-minute inactivity timeout (60s–604800s)
databricks postgres update-endpoint \
  projects/$PROJECT_ID/branches/$BRANCH_ID/endpoints/$ENDPOINT_ID \
  spec.suspension \
  --json '{
    "spec": {
      "suspend_timeout_duration": "300s"
    }
  }'
```
