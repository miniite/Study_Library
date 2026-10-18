---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery/08_Step_5_Implement_and_test_your_sol"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery - Step 5: Implement and test your solution

[← Step 4: Prepare your data sources](<07_Step_4_Prepare_your_data_sources.md>) · [overview ↑](<_index.md>) · section 8/8 of [Disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you use [managed disaster recovery](<../managed_disaster_recovery/_index.md>), you can trigger a planned failover from the account console to validate that your setup works end to end. The same procedure covers both DR tests and real outages. See [Fail over and fail back](<../managed_disaster_recovery/09_Fail_over_and_fail_back.md#fail-over-and-fail-back>).

Test your DR setup regularly. An untested DR plan often fails when you need it. Some teams switch active regions every few months on a schedule to validate assumptions, exercise processes, and keep the team familiar with the runbook.

Important

Test your DR solution in real-world conditions on a regular schedule.

If a test reveals a missing object or template, update your plan: remove the dependency, replicate it to the secondary workspace, or make it available another way.

Test the organizational and configuration changes too. Your DR plan affects your deployment pipeline, so the team must know what to keep in sync. After you set up DR workspaces, confirm that your infrastructure, jobs, notebooks, libraries, and other workspace objects are available in the secondary region.

Expand your standard work processes and configuration pipelines to deploy changes to all workspaces. Manage user identities across workspaces, and configure job automation and monitoring for the new workspaces.

Plan and test changes to your configuration tooling.

Configuration changes to plan and test

For each of the following, prepare a plan for failover and test all assumptions:

- **Ingestion**: Understand where your data sources are and where those sources get their data. Where possible, parameterize the source and use a separate configuration template for the secondary deployment and region.
- **Execution changes**: If you have a scheduler to trigger jobs or other actions, you might need a separate scheduler that works with the secondary deployment or its data sources.
- **Interactive connectivity**: Consider how configuration, authentication, and network connections might be affected by regional disruptions for any use of REST APIs, CLI tools, or other services such as JDBC/ODBC.
- **Automation changes**: For all automation tools.
- **Outputs**: For any tools that generate output data or logs.
- **Downstream changes**: For BI tools, dashboards, schedulers, and third-party integrations that read from or write to Azure Databricks, plan how to repoint them at the secondary workspace and notify their owners.

Test failover

### Test failover

Many scenarios can trigger DR: an unexpected outage in the cloud network, cloud storage, or another core service where you can't shut down gracefully; a planned shutdown or outage; or even periodic switching between regions as part of your test cycle.

To test failover, connect to the system and run a shutdown. Confirm that all jobs complete and clusters terminate.

A sync client (or CI/CD tooling) replicates relevant Azure Databricks objects and resources to the secondary workspace. To activate the secondary workspace, your process might include some or all of the following:

1. Run tests to confirm that the platform is up to date.
2. Disable pools and clusters on the primary region so that if the failed service returns online, the primary region does not start processing new data.
3. Run the recovery process for your data sources (see below).
4. Start relevant pools (or increase the `min_idle_instances` to a relevant number).
5. Start relevant clusters (if not terminated).
6. Change the concurrent run for jobs and run the relevant jobs. These could be one-time runs or periodic runs.
7. For any outside tool that uses a URL or domain name for your Azure Databricks workspace, update configurations to account for the new control plane. For example, update URLs for REST APIs and JDBC/ODBC connections. The Azure Databricks web application's customer-facing URL changes when the control plane changes, so notify your organization's users of the new URL.

**Recovery process details**

1. Check the date of the latest synced data. See [Disaster recovery industry terminology](#dr-terminology). The details of this step vary depending on how you synchronize data and your unique business needs.
2. Stabilize your data sources and ensure that they are all available. Include all external data sources, such as Azure Cloud SQL, and your Delta Lake, Parquet, or other files.
3. Find your streaming recovery point. Set up the process to restart from there and have a process ready to identify and eliminate potential duplicates (Delta Lake makes this easier).
4. Complete the data flow process and inform the users.

Test restore (failback)

### Test restore (failback)

Failback is easier to control and can be done in a maintenance window. Plan for some or all of the following steps:

1. Get confirmation that the primary region is restored.
2. Disable pools and clusters on the secondary region so it doesn't start processing new data.
3. Sync any new or modified assets in the secondary workspace back to the primary deployment. Depending on the design of your failover scripts, you might be able to run the same scripts to sync objects from the secondary (DR) region to the primary (production) region.
4. Sync any new data updates back to the primary deployment. You can use the audit trails of logs and Delta tables to guarantee no loss of data.
5. Shut down all workloads in the DR region.
6. Change the jobs and users URL to the primary region, and repoint downstream connections (BI tools, schedulers, third-party integrations) back to it.
7. Run tests to confirm that the platform is up to date.
8. Start relevant pools (or increase the `min_idle_instances` to a relevant number).
9. Start relevant clusters (if not terminated).
10. Change the concurrent run for jobs, and run relevant jobs. These could be one-time runs or periodic runs.
11. As needed, set up your secondary region again for future DR.

## Automation scripts, samples, and prototypes

For AWS and Azure, [managed disaster recovery](<../managed_disaster_recovery/_index.md>) handles workspace and managed-table replication without custom automation. The references below apply only if you're building a DIY solution outside managed DR's scope.

For DIY DR pipelines, use the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) to manage workspace assets as code and co-deploy to primary and secondary regions.

If you orchestrate Azure Databricks from Azure Data Factory, replicate the relevant ADF pipelines so they refer to a [linked service](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook) mapped to the secondary workspace.

## Additional resources

- [Overview of data protection options](https://learn.microsoft.com/en-us/azure/storage/blobs/data-protection-overview)
- [Best practices for Azure Storage data protection, backup, and recovery](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/recovery/data-protection-backup-recovery)
- [Overview of Azure Blob backup](https://learn.microsoft.com/en-us/azure/backup/blob-backup-overview)
- [Restore Azure blobs](https://learn.microsoft.com/en-us/azure/backup/blob-restore)
