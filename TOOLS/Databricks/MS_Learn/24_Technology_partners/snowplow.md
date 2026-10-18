---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/snowplow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/snowplow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Snowplow

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/snowplow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your Azure Databricks workspace to Snowplow, a behavioral data platform that collects first-party customer data and creates modeled tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/snowplow](https://learn.microsoft.com/en-us/azure/databricks/partners/ingestion/snowplow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Snowplow provides a behavioral data platform that collects first-party customer data in real-time from web, mobile, IoT, and server-side apps and creates modeled tables.

You can integrate your Databricks SQL warehouses and Azure Databricks clusters with Snowplow.

## Connect to Snowplow using Partner Connect

To connect to Snowplow using Partner Connect, see [Connect to ingestion partners using Partner Connect](<ingestion.md>).

Note

Partner Connect only supports SQL warehouses for Snowplow. To connect using a cluster, do so manually.

## Connect to Snowplow manually

Note

You can use Partner Connect to simplify the connection experience with a SQL warehouse.

To connect to Snowplow manually, see [Databricks destination configuration](https://docs.snowplow.io/docs/getting-started-on-snowplow-bdp-cloud/configuring-destinations/databricks/) and [Databricks loader](https://docs.snowplow.io/docs/pipeline-components-and-applications/loaders-storage-targets/snowplow-rdb-loader/loading-transformed-data/databricks-loader/) in the Snowplow documentation.

## Additional resources

Explore the following Snowplow resources:

- [Website](https://snowplow.io/)
- [Documentation](https://docs.snowplow.io/docs/)
- [Snowplow support](https://snowplow.io/contact-us)
