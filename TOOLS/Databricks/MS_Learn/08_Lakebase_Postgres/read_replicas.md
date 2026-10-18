---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/read_replicas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/read-replicas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read replicas

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/read-replicas)

<!-- explainer:start -->
> **From Microsoft Learn** - Scale your application with read replicas that provide independent read-only computes without duplicating data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/read-replicas](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/read-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Read replicas are independent read-only computes that perform read operations on the same data as your primary read-write compute. Lakebase read replicas don't replicate or duplicate data. Instead, read requests are served from the same storage layer. While your read-write queries are directed through your primary compute, read queries can be offloaded to one or more read replicas.

![Read replica project](<../_media/read_replica_project_5dca7c_2b5e2a.png>)

You can create read replicas for any branch in your project and configure the size of the compute allocated to each. Read replicas support Lakebase's autoscaling and scale-to-zero features, providing you with the same control over compute resources that you have with your primary compute.

## Read replica architecture

Your primary compute and read replicas send read requests to the same storage layer, ensuring that all computes read from a consistent data source. Read replicas are asynchronous, which means they are *eventually consistent*. As updates are made by your primary compute, the storage layer durably stores data changes and keeps read replica computes up to date with the most recent changes to maintain data consistency.

![Read replica architecture](<../_media/read_replica_architecture_cbe527_864d27.png>)

## Use cases

Lakebase read replicas have several key applications:

- **Horizontal scaling:** Distribute read requests across replicas to improve performance and increase throughput.
- **Analytics and reporting queries:** Offload resource-intensive analytics and reporting workloads to reduce load on your primary compute.
- **Read-only access:** Grant read-only access to users or applications that don't require write permissions.

## Benefits of Lakebase read replicas

- **No additional storage required:** Read replicas read from the same storage as your primary compute with no data duplication or replication.
- **Create them almost instantly:** With no data replication required, read replicas can be created in seconds.
- **Cost-efficient:** No additional storage costs, plus benefit from autoscaling and scale-to-zero features.
- **Instantly available:** Read replicas scale to zero without lag and are immediately up to date when they start.

## Create and manage read replicas

You can create read replicas using the Lakebase App. From the **Computes** tab on a branch, click **Add Read Replica** to instantly provision a new read replica compute.

Note

You can add up to 6 read replicas per branch. See [Project limits](<manage_projects.md#limits>).

For detailed instructions on creating and managing read replicas, see [Manage read replicas](<manage_read_replicas/_index.md>).

## Additional resources

- [Manage read replicas](<manage_read_replicas/_index.md>)
- [Metrics dashboard](<metrics/_index.md>) to view replication delay metrics for read replicas
- [Autoscaling](<autoscaling.md>)
- [Scale to zero](<scale_to_zero.md>)

- [Move data in and out of Lakebase](<move_data_in_and_out.md>) to compare read replicas with logical replication and other methods
