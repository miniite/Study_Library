---
id: "TOOLS/Databricks/MS_Learn/18_Compute/streaming/05_Workloads_that_are_not_streaming_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Streaming on serverless compute - Workloads that are not streaming pipelines

[← Incremental and triggered streaming](<04_Incremental_and_triggered_streamin.md>) · [Limitations →](<06_Limitations.md>) · section 5/6 of [Streaming on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Choose the right serverless product for streaming workloads on Databricks, including continuous pipelines, incremental ingestion, and managed connectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A workload that needs to hold a long-lived connection, listen on a port, or respond to incoming HTTP requests is not a streaming pipeline; it is an application. Do not run these workloads on a serverless job. The right Databricks options are:

- **Long-running services that need a persistent connection or HTTP endpoint**: Build the service with Databricks Apps. Databricks Apps is the serverless platform for hosting custom applications on Azure Databricks, including FastAPI, Flask, Streamlit, Dash, Gradio, Node.js, and Shiny apps. See [Databricks Apps](<../../19_Apps/databricks_apps.md>).
- **Incoming webhooks or event listeners**: Expose an HTTP endpoint on Databricks Apps or terminate the webhook in an external service and write events to cloud storage or a message bus, then pick them up with a serverless streaming pipeline.
- **Custom token or credential exchange**: Use [service principals](<../../25_Administration/service_principals.md>) with OAuth, or call the [Databricks REST APIs](https://learn.microsoft.com/en-us/azure/databricks/reference/api) from an app. Streaming pipelines do not hold per-user sessions or custom token state.

If you are evaluating whether your workload fits a streaming pipeline, ask:

- Does the workload read from an unbounded data source and write to a sink? If yes, it is a streaming pipeline.
- Does the workload need to hold a connection open to a client? If yes, it is an application; use Databricks Apps.
