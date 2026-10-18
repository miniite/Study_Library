---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test)

<!-- explainer:start -->
> **From Microsoft Learn** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Load testing measures how an AI Search endpoint performs under traffic so you can confirm its production readiness before you deploy. This page provides guidance, example code, and an example notebook for load testing AI Search endpoints. A load test can tell you about:

- Latency at different scaling levels
- Throughput limits and bottlenecks (requests per second, latency breakdown)
- Error rates under sustained load
- Resource utilization and capacity planning

For more information about load testing and related concepts, see [Load testing for serving endpoints](<../../15_Machine_learning/what_is_load_test.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Set up service principal authentication](<02_Step_1_Set_up_service_principal_au.md>)
3. [Step 2: Configure your load test](<03_Step_2_Configure_your_load_test.md>)
4. [Breaking point exploration (binary search mode)](<04_Breaking_point_exploration_binary.md>)
5. [Step 3. Design your query set](<05_Step_3_Design_your_query_set.md>)
6. [Step 5. Run the load test](<06_Step_5_Run_the_load_test.md>)
7. [Step 6. Interpret results](<07_Step_6_Interpret_results.md>)
8. [Identify the embedding model bottleneck](<08_Identify_the_embedding_model_bottl.md>)
9. [Step 7: Size your endpoint](<09_Step_7_Size_your_endpoint.md>)
10. [Troubleshooting](<10_Troubleshooting.md>)
11. [Summary of best practices](<11_Summary_of_best_practices.md>)
