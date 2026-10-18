---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/cli/07_Understanding_key_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with the Databricks CLI for Lakebase - Understanding key concepts

[← Managing synced tables](<06_Managing_synced_tables.md>) · [overview ↑](<_index.md>) · section 7/7 of [Get started with the Databricks CLI for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Get started with the Databricks CLI to manage Lakebase Postgres projects, branches, and computes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Long-running operations

Create, update, and delete commands are long-running operations. By default, the CLI waits for the operation to complete. Use `--no-wait` to return immediately and poll the status separately:

```bash
databricks postgres create-project $PROJECT_ID \
  --json '{"spec": {"display_name": "My Project"}}' \
  --no-wait
```

Poll the operation status:

```bash
databricks postgres get-operation projects/$PROJECT_ID/operations/operation-id
```

### Resource naming

Lakebase uses hierarchical resource names:

- **Projects**: `projects/{project_id}`. You specify the project ID when creating a project.
- **Branches**: `projects/{project_id}/branches/{branch_id}`. You specify the branch ID when creating a branch.
- **Endpoints**: `projects/{project_id}/branches/{branch_id}/endpoints/{endpoint_id}`. You specify the endpoint ID (like `primary` or `read-replica-1`) when creating an endpoint.

IDs must be 1-63 characters long, start with a lowercase letter, and contain only lowercase letters, numbers, and hyphens.

### Update masks

Update commands require an update mask that specifies which fields to modify. The mask is a field path like `spec.display_name` or a comma-separated list for multiple fields.

The `--json` payload contains the new values for those fields. Only the fields listed in the update mask are modified.

## Additional resources

- [Databricks CLI postgres commands reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/postgres-commands)
- [Create Postgres roles](<../postgres_roles/_index.md>)
- [Connect with psql](<../connect_psql.md>)
- [Manage branches](<../manage_branches/_index.md>)
- [Configure autoscaling](<../autoscaling.md>)
- [Serve lakehouse data with synced tables](<../sync_tables/_index.md>)
