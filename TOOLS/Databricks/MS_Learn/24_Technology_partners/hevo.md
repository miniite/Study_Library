---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/hevo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/hevo"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Hevo Data

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/hevo)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks to integrate with Hevo Data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/hevo](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/hevo); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hevo Data is an end-to-end data pipeline platform that allows you to ingest data from 150+ sources, load it into the Databricks lakehouse, then transform it to derive business insights.

You can connect to Hevo Data using a Databricks SQL warehouse (formerly Databricks SQL endpoints) or an Azure Databricks cluster.

## Connect to Hevo Data using Partner Connect

To connect to Hevo Data using Partner Connect, see [Connect to ingestion partners using Partner Connect](<ingestion.md>).

Note

Partner Connect only supports SQL warehouses for Hevo Data. To connect using a cluster, do so manually.

## Connect to Hevo Data manually

This section describes how to connect to Hevo Data manually.

Note

You can use Partner Connect to simplify the connection experience with a SQL warehouse.

To connect to Hevo Data manually, complete the following steps in the Hevo Data documentation:

1. [Create a Hevo Data account](https://docs.hevodata.com/getting-started/creating-your-hevo-account/creating-an-account/) or sign in to your exising Hevo account.
2. [Configure Databricks as a Destination](https://docs.hevodata.com/destinations/data-warehouses/databricks/).

## Next steps

Follow steps in the Hevo Data documentation to do the following:

1. [Create a Pipeline](https://docs.hevodata.com/pipelines/working-with-pipelines/creating-a-pipeline/) to move your data from a source system to the Databricks lakehouse.
2. Create [Models](https://docs.hevodata.com/transform/models/working-with-models/) and [Workflows](https://docs.hevodata.com/transform/workflows/working-with-workflows/#creating-a-workflow) to transform your data in the Databricks lakehouse for analysis and reporting.

## Additional resources

Explore the following Hevo Data resources:

- [Website](https://hevodata.com/)
- [Documentation](https://docs.hevodata.com/)
- [Support](https://docs.hevodata.com/introduction/support/)
