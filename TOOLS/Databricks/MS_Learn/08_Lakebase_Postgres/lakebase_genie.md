---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_genie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-genie"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Investigate and fix issues with Genie

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-genie)

<!-- explainer:start -->
> **From Microsoft Learn** - Ask Genie to investigate and fix a Postgres workload or schema issue, whether you spotted it or Insights did, and walk through a guided recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-genie](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-genie); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the Lakebase UI, Genie investigates and fixes your database. You describe a problem in your own words, and Genie reads the `system.lakebase` telemetry and your project's configuration to work out what's happening: live Postgres state, query plans, wait events, and DDL and schema-change history. Start from a problem you noticed yourself, or from an issue [Insights](<observability_ai_insights.md>) detected, where **Fix with Genie** hands over the diagnosis. Genie also helps you adjust a project's configuration.

Genie works as a step-by-step conversation. It shows its reasoning and asks you to approve each action, including the queries it runs while investigating. Any fix, including a database change, needs your explicit confirmation before it's applied.

This page walks through a common production incident, a deploy that drops a column the application still queries, to show what asking Genie for help looks like end to end.

## Prerequisites

- A Lakebase project on AWS or Azure. See [Get a Postgres database](<get_started.md>).
- For an investigation grounded in captured telemetry: the **Lakebase Observability in System Tables** preview enabled, plus either access to the `system.lakebase` tables or access to an insight generated from them. Without one of those, Genie works from the project's current state and configuration. See [Lakebase telemetry in system tables](<observability_telemetry_reference/_index.md>).

## The scenario

A schema change runs `ALTER TABLE users DROP COLUMN bio` as part of a routine deploy. The application still reads that column on its profile page. Within minutes, profile-page requests start failing with `column "bio" does not exist`, and the application's error rate climbs.

## How a Genie investigation flows

What Genie finds and recommends depends on your data and the issue behind it, so your investigation differs in its details. Open Genie from your project, which picks up your project, branch, and endpoint context automatically, and describe the symptom. A typical investigation moves through four stages:

### You describe the symptom

Ask in plain language: *"Why is the error rate up?"* You don't need to know the cause, the failing query, or which table is involved.

### Genie correlates and reads history

It ties the error to the failing query, then checks DDL history for what changed. DDL history doesn't capture every change (one made just as a compute resumes from scale-to-zero can be missed), so when a record is missing, Genie says so and falls back to comparing the table's current columns against what the query expects. Either way, it identifies `bio` as the dropped column. This is the same history [Insights](<observability_ai_insights.md>) reads, so Genie can pick up where a background insight left off.

### Genie proposes a recovery, grounded in what it found

Typically it starts with a point-in-time [branch](<branches/_index.md>) created just before the change: an instant, copy-on-write clone that shares storage with production, so it's cheap enough to spin up for any fix. From there, recovery is a conversation: Genie might copy the missing data back into your current table, or switch your application to the restored branch. Some paths need a detail from you along the way, such as a connection string Genie can't discover on its own.

### You confirm before anything is applied

Genie never restores, modifies, or applies a fix on its own. It reports the actions it takes, but verify consequential ones (a restore point, a deleted branch) in the Lakebase UI before you rely on them.

## Limitations

- Some generic Genie UI elements, such as Customizations, Automations, Spaces, and Add context, appear in Genie but have no effect in Lakebase.
- A Genie conversation continued from outside the Lakebase UI (for example, from a notebook) keeps the conversation history but loses the original page's tools and context. Start new investigations from inside the Lakebase project for the most reliable results.
- Branches and endpoints appear by internal ID, not a display name like "production." If Genie's answer is ambiguous about which branch or endpoint it means, cross-reference the ID in the Lakebase UI. For more, see the [telemetry limitations](<observability_telemetry_reference/11_Limitations.md#limitations>).

## Next steps

- **[Detect issues with Insights](<observability_ai_insights.md>)**: have issues like this detected on a schedule, before you think to ask.
- **[Lakebase telemetry in system tables](<observability_telemetry_reference/_index.md>)**: the tables Genie reads, and current limitations.
- **Restore a project**: Learn more about point-in-time recovery outside Genie. See [Point-in-time restore](<point_in_time_restore.md>).
