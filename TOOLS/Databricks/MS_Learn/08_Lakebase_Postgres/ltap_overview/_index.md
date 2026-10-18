---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/ltap_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# LTAP architecture

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how the LTAP architecture serves OLTP and OLAP on one logical copy of Lakebase data, without ETL, replicas, or CDC pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/ltap-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lake Transactional/Analytical Processing (LTAP) is a data architecture that serves both transactional (OLTP) and analytical (OLAP) workloads from a unified data storage layer in the lake, under one governance model, so you don't have to keep separate transactional and analytical systems in sync. It removes the change data capture (CDC), replication, and transformation pipelines that teams traditionally maintain to copy operational data into a separate analytical system. Azure Databricks builds LTAP on the Lakebase storage architecture. For the announcement, see [Databricks launches LTAP: the first Lake Transactional/Analytical Processing architecture](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-ltap-first-lake-transactionalanalytical).

LTAP is an architecture, not a single feature. Azure Databricks delivers it through a set of Lakebase capabilities that are actively being developed and expanded. The capabilities available to you depend on your cloud. This page explains the architecture. For the capabilities you can use today on your cloud, see [Capabilities that implement LTAP](#ltap-capabilities).

Important

Before you read this page, read [Lakebase architecture](<../architecture/_index.md>) to understand the Lakebase architecture and its components: stateless Postgres compute, safekeepers, pageservers, and cloud object storage. LTAP builds directly on how Lakebase separates compute from storage, and the rest of this page assumes that foundation.

## Sections (read in order)

1. [The cost of keeping two stacks in sync](<01_The_cost_of_keeping_two_stacks_in.md>)
2. [How LTAP unifies data at the storage layer](<02_How_LTAP_unifies_data_at_the_stora.md>)
3. [The three pillars of LTAP](<03_The_three_pillars_of_LTAP.md>)
4. [Capabilities that implement LTAP](<04_Capabilities_that_implement_LTAP.md>)
5. [How to approach implementation](<05_How_to_approach_implementation.md>)
