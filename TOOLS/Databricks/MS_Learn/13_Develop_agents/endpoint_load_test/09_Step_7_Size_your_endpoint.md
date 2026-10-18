---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/09_Step_7_Size_your_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Step 7: Size your endpoint

[← Identify the embedding model bottleneck](<08_Identify_the_embedding_model_bottl.md>) · [Troubleshooting →](<10_Troubleshooting.md>) · section 9/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use the notebook's recommendation

After analyzing results, the notebook asks you to:

1. Select the row that best meets your latency requirements.
2. Input your application's desired RPS.

The notebook then displays a recommended endpoint size. It calculates the required capacity based on the following:

- Your target RPS
- Observed latency at different concurrency levels
- Success rate thresholds
- Safety margin (typically 2x expected peak load)

### Scaling considerations

**Standard endpoints:**

- Scale up automatically to support index size
- Scale up manually to support throughput
- Scale down automatically when indexes are deleted
- Scale down manually to reduce capacity

**Storage-optimized endpoints:**

- Scale up automatically to support index size
- Scale down automatically when indexes are deleted

## Step 8: Validate final configuration

After updating your endpoint configuration:

1. Wait for the endpoint to be ready. This can take several minutes.
2. Run the final validation test in the notebook.
3. Confirm performance meets your requirements:
   - RPS ≥ target throughput
   - P95 latency meets SLA
   - Success rate > 99.5%
   - No sustained errors

If validation fails, try the following:

- Increase endpoint capacity
- Optimize query complexity
- Review filter performance
- Check embedding endpoint configuration

## When to re-test

To maintain performance visibility, it's a good idea to run baseline load tests quarterly. You should also re-test when you make any of the following changes:

- Change query patterns or complexity
- Update the AI Search index
- Modify filter configurations
- Expect significant traffic increases
- Deploy new features or optimizations
- Change from standard to storage-optimized endpoint types
