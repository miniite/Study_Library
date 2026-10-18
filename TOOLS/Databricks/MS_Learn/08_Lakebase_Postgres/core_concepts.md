---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/core_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/core-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the core concepts that make Lakebase unique: projects, autoscaling, scale-to-zero, branches, computes and endpoints, high availability, and read replicas.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase provides a set of features that enable you to develop, test, and scale your database applications efficiently. This section introduces the core concepts that differentiate Lakebase from traditional database systems.

## Architecture

Lakebase separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage. Understanding this separation explains why the concepts below, from instant branches to scale-to-zero, work the way they do.

Learn more: [Architecture](<architecture/_index.md>)

## Projects

A Lakebase project is the top-level container for all your database resources. Each project belongs to an Azure Databricks workspace and contains one or more branches, each with its own compute and databases.

```
Project
└── Branch (e.g., production)
    ├── Compute (read-write)
    └── Database (e.g., databricks_postgres)
```

Learn more: [Projects](<projects_f51e42.md>) | [Manage projects](<manage_projects.md>)

## Autoscaling

Lakebase automatically adjusts compute resources based on your workload demands. As your application's traffic increases or decreases, compute resources scale up or down within your configured range without manual intervention or downtime.

**Key benefits:**

- **Automatic adjustment:** Resources scale based on actual demand.
- **No downtime:** Scaling within your configured range happens without interrupting connections. However, changing the minimum or maximum CU configuration might cause a brief interruption.
- **Cost optimization:** Pay only for the resources you actually use.
- **Performance consistency:** Maintain responsive performance during traffic spikes.

Learn more: [Autoscaling](<autoscaling.md>) | [Configure autoscaling](<manage_computes/01_Understanding_computes.md#autoscaling>)

## Scale-to-zero

When your database is idle, Lakebase can automatically scale compute resources down to zero, eliminating costs for unused capacity. When activity resumes, your compute automatically scales back up in seconds.

**Key benefits:**

- **Zero idle costs:** No compute charges when your database is inactive.
- **Instant resume:** Databases wake up automatically when accessed.
- **Development-friendly:** Ideal for development and staging environments with intermittent usage.
- **Automatic management:** No manual intervention required.

Learn more: [Scale to zero](<scale_to_zero.md>) | [Configure scale-to-zero](<manage_computes/01_Understanding_computes.md#scale-to-zero>)

## Database branches

Database branches in Lakebase work similarly to Git branches for your code. You can create instant, isolated branches for development, testing, or experimentation without duplicating data or impacting your production environment.

**Key benefits:**

- **Instant creation:** Branches are created in seconds using copy-on-write technology.
- **Cost-efficient:** Only modified data is stored separately, minimizing storage costs.
- **Isolated environments:** Test changes safely without affecting your primary database.
- **Collaboration:** Team members can work on separate branches simultaneously.

Learn more: [Database branches](<branches/_index.md>) | [Manage branches](<manage_branches/_index.md>)

## Computes and endpoints

A Lakebase **endpoint** is the stable connection point your application uses to reach a database. Behind each endpoint, one or more compute instances handle query processing. Your connection string stays the same even as you scale compute resources or add high availability.

A branch typically has one read-write endpoint (your primary compute) and optionally one or more read-only endpoints (read replicas).

Learn more: [Computes and endpoints](<computes_and_endpoints.md>) | [Manage computes](<manage_computes/_index.md>)

## Storage architecture

Lakebase stores data in a distributed storage layer that is separate from compute. Storage is zone-redundant and persists independently of compute status, whether compute is running, paused, or failing over. This storage separation enables instant branches, read replicas, and scale-to-zero without data duplication.

**Key benefits:**

- **Highly available storage:** Azure Databricks maintains highly available storage independently of your HA compute setting.
- **Persists through compute changes:** Storage remains available through compute failures, pauses, or configuration changes.
- **Foundation for branches and replicas:** Instant branch creation and read replicas both rely on multiple compute instances sharing the same storage layer.

Learn more: [Storage architecture](<storage_architecture.md>)

## High availability

High availability pairs a primary read/write compute with one or more secondary compute instances distributed across availability zones. When the primary becomes unavailable, Lakebase automatically promotes a secondary and your application continues from the last committed transaction. Your connection string remains unchanged throughout. Storage is already highly available. Enabling HA adds compute-level redundancy for automatic failover.

**Key benefits:**

- **Automatic failover:** Lakebase promotes a secondary compute instance without manual intervention.
- **No data loss:** Failover preserves all committed transactions.
- **Stable connection strings:** Your application does not need to change its connection configuration after a failover.

Learn more: [High availability](<high_availability/_index.md>) | [Manage high availability](<manage_high_availability/_index.md>)

## Read replicas

Read replicas are independent read-only computes that perform read operations on the same data as your primary read-write compute. Unlike traditional replicas, Lakebase read replicas don't duplicate data. They read from the same storage layer, enabling instant creation and eliminating additional storage costs.

**Key benefits:**

- **Horizontal scaling:** Distribute read requests across multiple replicas.
- **No data duplication:** All replicas read from the same storage.
- **Instant creation:** Available in seconds without data copying.
- **Cost-efficient:** No additional storage costs, plus autoscaling and scale-to-zero support.

Learn more: [Read replicas](<read_replicas.md>) | [Manage read replicas](<manage_read_replicas/_index.md>)

## How they work together

These core concepts work together to create a powerful and flexible database platform:

1. **Projects** organize all your database resources and belong to An Azure Databricks workspace.
2. **Autoscaling** ensures each branch has the right amount of compute based on demand.
3. **Scale-to-zero** reduces costs on idle branches by suspending compute when not in use.
4. **Database branches** let you create isolated environments for development and testing without duplicating data.
5. **Computes and endpoints** provide stable connection points as you scale or reconfigure your infrastructure.
6. **Storage architecture** keeps your data zone-redundant and highly available, independent of compute state.
7. **High availability** adds compute-level redundancy and automatic failover across availability zones for production workloads.
8. **Read replicas** distribute read traffic across additional compute instances.

This architecture enables you to build and scale database applications with greater flexibility, lower costs, and less operational overhead than traditional database systems.
