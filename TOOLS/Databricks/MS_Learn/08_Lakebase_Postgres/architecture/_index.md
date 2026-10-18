---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase architecture

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Lakebase separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase separates storage from compute. The Postgres engine that runs your queries is stateless, and your data lives in a durable storage layer that persists independently. This separation is what makes autoscaling, scale-to-zero, instant branches, read replicas, and fast failover possible.

To show what Lakebase changes, this page starts with the traditional, single-machine database design for contrast, then explains how Lakebase separates that same design into independent layers and what each piece does.

## Sections (read in order)

1. [How a traditional database is built](<01_How_a_traditional_database_is_buil.md>)
2. [The Lakebase architecture](<02_The_Lakebase_architecture.md>)
3. [Storage layer](<03_Storage_layer.md>)
4. [How a write works](<04_How_a_write_works.md>)
5. [What this architecture enables](<05_What_this_architecture_enables.md>)
