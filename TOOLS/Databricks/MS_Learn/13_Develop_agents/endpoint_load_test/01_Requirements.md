---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Requirements

[← overview](<_index.md>) · [Step 1: Set up service principal authentication →](<02_Step_1_Set_up_service_principal_au.md>) · section 1/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before starting these steps, you must have a deployed AI Search endpoint and a service principal with **Can Query** permissions on the endpoint. See  [Step 1: Set up service principal authentication](#step-1).

Download and import a copy of the following files and example notebook to your Azure Databricks workspace:

- [input.json](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/load-test/input.json). This is an example of the `input.json` file that specifies the payload that is sent by all concurrent connections to your endpoint. You can have multiple files if needed. If you use the example notebook, this file is generated automatically from the provided input table.
- [fast\_vs\_load\_test\_async\_load.py](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/load-test/fast_vs_load_test_async_load.py). Upload this script to your workspace (for example, `/Workspace/Users/<your-username>/fast_vs_load_test_async_load.py`) and set the `locust_script_path` notebook parameter to its path. This script handles authentication, payload delivery, and debug metrics collection.
- The following [example notebook](#notebook), which runs the load tests. For best performance, run this notebook on a single-node cluster with a large number of cores (Locust scales across all available CPUs). High memory is recommended for queries with pre-generated embeddings.

## Example notebook and quickstart

Use the following example notebook to get started. It supports two exploration modes: a gradual sweep that tests specific concurrency levels you define, and a binary search mode that automatically finds the maximum sustainable QPS (breaking point) in a few steps. All parameters are configured using widgets, so the notebook can run interactively or as a Databricks Job without code edits.

#### Locust load test notebook

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/vector-search-load-test.html)

## Load testing framework: Locust

[Locust](https://locust.io/) is an open-source load testing framework that allows you to do the following:

- Vary the number of concurrent client connections
- Control how fast connections spawn
- Measure endpoint performance throughout the test
- Auto-detect and use all available CPU cores

The example notebook uses the `--processes -1` flag to auto-detect CPU cores and fully utilize them.

If Locust is bottlenecked by the CPU, a message appears in the output.
