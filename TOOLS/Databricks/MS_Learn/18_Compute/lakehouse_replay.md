---
id: "TOOLS/Databricks/MS_Learn/18_Compute/lakehouse_replay"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/lakehouse-replay"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Replay

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/lakehouse-replay)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Lakehouse Replay, a Databricks service that automatically tests upcoming runtime releases against serverless workloads to detect regressions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/lakehouse-replay](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/lakehouse-replay); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control the enablement of this feature from the workspace **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Lakehouse Replay improves the quality and stability of future Databricks Runtime releases by automatically replaying a small subset of read-only workloads from your workspace against upcoming runtime versions before they reach production. When a workload succeeds in production but fails on the upcoming runtime version, Azure Databricks identifies and fixes the regression before that version ships. This makes runtime upgrades safer, with no setup, configuration, or maintenance required.

Lakehouse Replay samples workloads only from serverless compute, but the regressions it catches improve every Databricks Runtime release, including both classic and serverless. Running on serverless lets Azure Databricks perform this testing on managed compute, so the replay work is not billed to you.

## How Lakehouse Replay works

Lakehouse Replay uses shadow execution to test upcoming runtime versions:

1. Your workloads run on production as usual.
2. Lakehouse Replay selects a small subset of safe, read-only workloads for testing.
3. Lakehouse Replay reruns the Spark plans from the selected workloads on Azure Databricks-managed shadow compute running an upcoming runtime version.
4. If a workload succeeds in production but fails on the shadow compute, Databricks investigates and resolves the regression before releasing the runtime version.

Shadow compute runs entirely within your Azure Databricks workspace and has no impact on your production workloads or jobs.

## What Lakehouse Replay replays

When you enable Lakehouse Replay, Azure Databricks automatically determines which of your workloads are eligible to replay.

Currently, Lakehouse Replay focuses on read-only SQL and DataFrame workloads that run on serverless compute (serverless SQL warehouses and serverless notebooks, and serverless jobs) and reads on Unity Catalog Delta tables. Support for additional workload types is expanding, so more of your workloads will automatically be replayed as coverage grows.

For DataFrame workloads, Lakehouse Replay replays only the Spark plan submitted to the production cluster. Preceding Python cells are not executed.

## Data security and privacy

Lakehouse Replay does not change your existing data security and privacy posture:

- **No data export**: Lakehouse Replay compares only execution status and runtime metrics to detect discrepancies. It does not read, export, or store query results.
- **Run with the same permissions**: Replayed workloads run with the same user identity as the original production query and respect Unity Catalog permissions at the time of replay.
- **Isolated execution**: The Azure Databricks shadow compute used for replay is isolated from your production compute and cannot access external APIs, databases, or other workspaces.

## Billing

Lakehouse Replay uses Databricks-managed serverless compute to run the replay, and customers are not billed for related compute costs. Replayed workloads may incur minimal object storage API costs, as a replayed workload reads data using the same permissions and storage path as the original workload.

## Audit logs

Lakehouse Replay activity is recorded in the audit log system table under the `lakehouseReplay` service. See [Lakehouse Replay events](<../25_Administration/audit_logs_05dc40/_index.md>).

## Frequently asked questions

- [Do I need to do anything to use Lakehouse Replay?](#do-i-need-to-do-anything-to-use-lakehouse-replay)
- [Does Lakehouse Replay affect my production workloads?](#does-lakehouse-replay-affect-my-production-workloads)
- [How do I know if my workloads are being replayed?](#how-do-i-know-if-my-workloads-are-being-replayed)
- [How frequently are workloads replayed?](#how-frequently-are-workloads-replayed)
- [What if a replayed workload fails?](#what-if-a-replayed-workload-fails)
- [What types of regressions does Lakehouse Replay detect?](#what-types-of-regressions-does-lakehouse-replay-detect)

### Do I need to do anything to use Lakehouse Replay?

No. If enabled in your workspace, Lakehouse Replay runs automatically with no setup, configuration, or maintenance.

### Does Lakehouse Replay affect my production workloads?

No. Shadow compute runs separately from your production compute and does not affect running workloads, job schedules, or query performance.

### How do I know if my workloads are being replayed?

Replayed workloads do not appear in your job run history or query history. Lakehouse Replay activity is available in the audit log system table.

### How frequently are workloads replayed?

Sampling frequency is probabilistic and based on workspace traffic and workload type. Most workloads are replayed within one hour of the original execution.

### What if a replayed workload fails?

If a workload fails on the shadow compute but succeeds on production, Azure Databricks investigates. If Azure Databricks confirms the failure as a regression, Azure Databricks resolves the issue before releasing the runtime version. Azure Databricks does not notify you of individual failures unless it needs additional context.

### What types of regressions does Lakehouse Replay detect?

Lakehouse Replay detects execution failures. These are workloads that succeed in production but fail on the upcoming runtime version.
