---
id: "TOOLS/Databricks/MS_Learn/18_Compute/lakeguard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/lakeguard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How does Databricks enforce user isolation?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/lakeguard)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Unity Catalog and Lakeguard enforce data governance and user isolation on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/lakeguard](https://learn.microsoft.com/en-us/azure/databricks/compute/lakeguard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how Azure Databricks uses Lakeguard to enforce user isolation in shared compute environments and fine-grained access control in dedicated compute.

## What is Lakeguard?

Lakeguard is a set of technologies on Databricks that enforce code isolation and data filtering so multiple users can share the same compute resource securely and cost‑effectively, and access data with fine‑grained access controls in place on compute offering privileged machine access.

## How does Lakeguard work?

In shared compute environments such as standard classic compute, serverless compute, and SQL warehouses, Lakeguard isolates user code from the Spark engine and from other users. This design enables many users to share the same compute resources while keeping strict boundaries between users, the Spark driver, and executors. Because this isolation is in place, standard compute can natively enforce fine-grained access controls, such as row filters and column masks.

Dedicated compute uses the classic Spark architecture, where user code isn't isolated from the engine, so it can't enforce fine-grained access controls in place without risking over-fetching. Instead, dedicated compute delegates data filtering to your workspace's serverless compute, which is Lakeguard-isolated and performs the filtering on its behalf. This is why fine-grained access control on dedicated compute requires your workspace to be enabled for serverless compute. See [Fine-grained access control on dedicated compute](<single_user_fgac/_index.md>).

### Classic Spark architecture

The following image shows how in the traditional Spark architecture, user applications share a JVM with privileged access to the underlying machine.

![Traditional Spark architecture](<../_media/traditional_spark_arch_ee9d4a_25fdf2.png>)

### Lakeguard architecture

Lakeguard isolates all user code using secure containers. This allows multiple workloads to run on the same compute resource while maintaining strict isolation between users.

![Lakeguard architecture](<../_media/lakeguard_arch_94ecaa_cfad0b.png>)

### Spark client isolation

Lakeguard isolates client applications from the Spark driver and from each other using two key components:

- **Spark Connect**: Lakeguard uses Spark Connect (introduced with Apache Spark 3.4) to decouple client applications from the driver. Client applications and drivers no longer share the same JVM or classpath. This separation prevents unauthorized data access. This design also prevents users from accessing data resulting from over‑fetching when queries include row‑ or column‑level filters.

  Note

  Spark Connect defers analysis and name resolution to execution time, which may change the behavior of your code. See [Compare Spark Connect to Spark Classic](<../22_Apache_Spark/connect_vs_classic.md>).
- **Container sandboxing**: Each client application runs in its own isolated container environment. This prevents user code from accessing other users' data or the underlying machine. The sandboxing uses container-based isolation techniques to create secure boundaries between users.

### UDF isolation

By default, Spark executors do not isolate UDFs. That lack of isolation can allow UDFs to write files or access the underlying machine.

Lakeguard isolates user-defined code, including UDFs, on Spark executors by:

- Sandboxing the execution environment on Spark executors.
- Isolating egress network traffic from UDFs to prevent unauthorized external access.
- Replicating the client environment into the UDF sandbox so users can access required libraries.

This isolation applies to UDFs on standard compute and to Python UDFs on serverless compute and SQL warehouses.
