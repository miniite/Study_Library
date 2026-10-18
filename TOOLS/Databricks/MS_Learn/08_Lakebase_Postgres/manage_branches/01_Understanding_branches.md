---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/01_Understanding_branches"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Understanding branches

[← overview](<_index.md>) · [Create and manage branches - Create a branch →](<02_Create_and_manage_branches_Create.md>) · section 1/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Branch overview

A branch in Lakebase Postgres is an independent database environment that shares storage with its parent branch through copy-on-write. Branches enable you to:

- Create isolated development and testing environments
- Test applications against realistic data sets
- Implement database development workflows

### Branch types and strategies

When creating a branch, you can choose from several options depending on your specific needs. Each option creates a branch with different data characteristics and use cases.

| Option | Description |
| --- | --- |
| **Branch data and schema** | Creates a branch from the latest state of your parent branch. Ideal for development, testing with current data, and feature branches. |
| **Branch data and schema from a past point in time** | Creates a branch from a specific point in time within your restore window. Useful for point-in-time recovery, historical analysis, and [querying data at a point in time](<../point_in_time_branching.md>). Use the date picker to select the desired point in time. |

### Branch expiration

Branch expiration allows you to set automatic deletion timestamps on branches. When a branch reaches its expiration time, it is automatically deleted. This feature helps manage temporary branches and reduce storage costs.

#### Why use branch expiration

Branch expiration is ideal for temporary branches that have predictable lifespans:

- **CI/CD environments:** Test branches that should clean up after pipeline completion.
- **Feature development:** Time-boxed feature branches with known deadlines.
- **Automated testing:** Ephemeral test environments created by scripts.
- **Development workflows:** Temporary environments that don't need to persist indefinitely.

Without automatic expiration, these branches accumulate over time, increasing storage costs and project clutter.

Important

Expiration also affects how a branch is billed for storage. An expiring branch is billed only for the data that changes on it, while a permanent branch (no expiration) is billed for its full data size. See [How branching impacts resource consumption](<../branches/_index.md>).

Tip

Example expiration durations: CI/CD pipelines (2-4 hours), demos (24-48 hours), feature development (1-7 days), long-term testing (30 days).

#### How branch expiration works

Branch expiration uses a time-to-live (TTL) model. When you set an expiration on a branch, you're defining how long the branch should exist before automatic deletion.

When you set an expiration timestamp on a branch:

1. The system stores both the expiration timestamp (the scheduled date and time when the branch will be deleted) and the TTL interval (the duration between creation or update and expiration)
2. A background process monitors branches and deletes them after their expiration time is reached
3. If you reset a branch from its parent, the TTL countdown restarts using the original interval

Important

Branch deletion is permanent and cannot be recovered. All associated data and compute resources are also deleted. Verify expiration times carefully before setting them.

#### Branch expiration restrictions

To maintain system integrity, expiration timestamps cannot be added to:

- **Protected branches:** Cannot expire protected branches or protect branches with expiration.
- **Default branches:** Cannot expire default branches or set expiring branches as default.
- **Parent branches:** Cannot expire branches that have children or create children from expiring branches.

Note

When a branch expires and is deleted, all associated compute resources are also deleted. Ensure any critical workloads are migrated before expiration.

#### Maximum expiration period

The maximum expiration period is 30 days from the current time. If you need a branch to persist longer than 30 days, you can update the expiration timestamp before it expires to extend its lifetime.
