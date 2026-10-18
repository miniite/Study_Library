---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_3c14af/04_4_Test_recovery_procedures"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliability - 4. Test recovery procedures

[← 3. Design for autoscaling](<03_3_Design_for_autoscaling.md>) · [overview ↑](<_index.md>) · section 4/4 of [Best practices for reliability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Best practices for reliability on Azure Databricks: design for failure, use ACID Delta Lake storage, autoscale workloads, automate recovery, and test resilience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reliability/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Recover from Structured Streaming query failures

Structured Streaming provides fault tolerance and data consistency for streaming queries. Using Lakeflow Jobs, you can easily configure your Structured Streaming queries to automatically restart on failure. By enabling checkpointing for a streaming query, you can restart the query after a failure. The restarted query continues from where the failed query left off. See [Structured Streaming checkpoints](<../../22_Apache_Spark/checkpoints/_index.md>) and [Production considerations for Structured Streaming](<../../07_Data_Engineering/production_5d6866/_index.md>).

### Recover ETL jobs using data time travel capabilities

Despite thorough testing, a job may fail in production or produce unexpected, even invalid, data. Sometimes this can be fixed with an additional job after understanding the source of the problem and fixing the pipeline that caused the problem in the first place. However, often this is not straightforward and the job in question should be rolled back. Using [Delta Time](<../../21_Tables/history/03_Time_travel.md#time-travel>) travel, users can easily roll back changes to an older version or timestamp, repair the pipeline, and restart the fixed pipeline.

A convenient way to do so is the [`RESTORE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-restore) command.

### Leverage a job automation framework with built-in recovery

[Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) are designed for recovery. When a task in a multi-task job fails (and, as such, all dependent tasks), jobs provide a matrix view of the runs that allows you to investigate the problem that caused the failure, see [View runs for a single job](<../../07_Data_Engineering/monitor/_index.md>). Whether it was a short network issue or a real issue in the data, you can fix it and start a repair run in Lakeflow Jobs. It will run only the failed and dependent tasks and keep the successful results from the earlier run, saving time and money, see [Troubleshoot and repair job failures](<../../07_Data_Engineering/repair_job_failures.md>).

### Configure high availability and disaster recovery

#### Implement high availability strategies

Design your Databricks deployment for high availability to minimize downtime and ensure business continuity:

**Control plane high availability**: Databricks provides a 99.9% SLA for the control plane with no customer configuration required. The control plane is automatically deployed across multiple availability zones.

**Compute high availability**: Deploy cluster nodes across multiple availability zones by providing subnets in different zones. Databricks automatically distributes nodes for fault tolerance. Configure job retries to automatically recover from transient failures.

**Storage high availability**: Use cloud provider redundancy options (ZRS on Azure, multi-AZ replication on AWS/GCP) to protect against zonal failures.

**Network high availability**: Deploy network infrastructure (subnets, NAT gateways, VPN connections) across multiple availability zones to eliminate single points of failure.

For deployment guidance on HA configuration, see [Phase 10: Design high availability and disaster recovery](<../ha_dr.md>).

#### Configure a disaster recovery pattern

For a cloud-native data analytics platform like Azure Databricks, a clear disaster recovery pattern is critical. It's critical that your data teams can use the Azure Databricks platform even in the rare event of a regional, service-wide outage of a cloud service provider, whether caused by a regional disaster such as a hurricane, earthquake, or some other source.

Azure Databricks is often a core part of an overall data ecosystem that includes many services, including upstream data ingestion services (batch/streaming), cloud-native storage such as Azure Data Lake Storage, downstream tools and services such as business intelligence apps, and orchestration tooling. Some of your use cases may be particularly sensitive to a regional service-wide outage.

[Disaster recovery](<../../25_Administration/disaster_recovery/_index.md>) involves a set of policies, tools, and procedures that enable the recovery or continuation of vital technology infrastructure and systems following a natural or human-induced disaster. A large cloud service such as Azure serves many customers and has built-in protections against a single failure. For example, a region is a group of buildings connected to different power sources to ensure that a single power outage will not bring down a region. However, cloud region failures can occur, and the severity of the failure and its impact on your business can vary.

**Disaster recovery implementation**:

- Define the Recovery Time Objective (RTO) and Recovery Point Objective (RPO) for your organization
- Use infrastructure as code (Terraform, Asset Bundles) to rapidly rebuild workspaces in a DR region
- Replicate Unity Catalog metadata using metastore backup and import procedures
- Implement Delta table replication to the DR region using DEEP CLONE for critical datasets
- Configure cloud provider storage replication for automatic data replication
- Test DR procedures regularly to ensure readiness and refine recovery processes

For step-by-step DR configuration guidance, see [Phase 10: Design high availability and disaster recovery](<../ha_dr.md>).

## 5. Automate deployments and workloads

See [Operational Excellence - Automate deployments and workloads](<../best_practices_32ca30/02_2_Automate_deployments_and_workloa.md#2-automate-deployments-and-workloads>).

## 6. Monitor systems and workloads

See [Operational Excellence - Set up monitoring, alerting, and logging](<../best_practices_32ca30/_index.md>).
