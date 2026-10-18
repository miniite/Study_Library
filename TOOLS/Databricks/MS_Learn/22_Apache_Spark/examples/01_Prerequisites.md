---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/examples/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Real-time mode examples - Prerequisites

[← overview](<_index.md>) · [Stateless query examples →](<02_Stateless_query_examples.md>) · section 1/5 of [Real-time mode examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Explore code examples for real-time mode (RTM) in Structured Streaming, including Kafka and Lakebase sinks, stateful queries, aggregations, and custom sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run the examples on this page, you need:

- A real-time mode cluster configured and running. See [Set up real-time mode](<../setup.md>) for requirements and configuration, or [Tutorial: Run a real-time streaming workload](<../tutorial_f2e6f7.md>) for a step-by-step tutorial.
- Basic familiarity with Structured Streaming concepts. See [Structured Streaming concepts](<../concepts.md>) if you're new to streaming.
- Access to supported streaming sources and sinks:

  - For Kafka examples: A Kafka broker with input/output topics configured
  - For Lakebase examples: A Lakebase database. See [Requirements](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/lakebase#reqs) for requirements.
  - For custom sink examples: Target database or service configured (PostgreSQL for the example provided)

Note

The examples use placeholder values like `broker_address`, `input_topic`, and `checkpoint_location`. Replace these with your actual configuration values before running the code.
