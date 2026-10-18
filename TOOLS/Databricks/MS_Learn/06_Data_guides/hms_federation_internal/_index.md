---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_internal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Hive metastore federation for a legacy workspace Hive metastore

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable Hive metastore federation for internal Azure Databricks workspace Hive metastores. Hive metastore federation enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to federate your legacy Azure Databricks Hive metastore so that your organization can work with your Hive metastore tables using Unity Catalog.

For an overview of Hive metastore federation, see [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<../hms_federation_concepts/_index.md>).

## Sections (read in order)

1. [Requirements + Step 1: Connect Unity Catalog to your Hive metastore](<01_Requirements_Step_1_Connect_Unity.md>)
2. [Step 2: Create external locations for data in your internal legacy Hive metastore](<02_Step_2_Create_external_locations_f.md>)
3. [Step 3: Create a foreign catalog](<03_Step_3_Create_a_foreign_catalog.md>)
