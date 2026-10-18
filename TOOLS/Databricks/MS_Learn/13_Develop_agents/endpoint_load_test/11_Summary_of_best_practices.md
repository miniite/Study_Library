---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/endpoint_load_test/11_Summary_of_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for AI Search endpoints - Summary of best practices

[← Troubleshooting](<10_Troubleshooting.md>) · [overview ↑](<_index.md>) · section 11/11 of [Configure a load test for AI Search endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Load test a Databricks AI Search endpoint to measure latency, throughput, and error rates, find its maximum sustainable QPS, and size it for production.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test](https://learn.microsoft.com/en-us/azure/databricks/ai-search/endpoint-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Test configuration

- Run tests for at least 5 minutes at peak load.
- Use OAuth service principals for authentication.
- Create realistic query payloads that match expected production queries.
- Test with production-like filters and parameters.
- Include a warmup period before measuring.
- Test at multiple concurrency levels.
- Track P95/P99 latencies, not just averages.
- Test both cached and uncached performance.

  ```python
  # Conservative approach: Size endpoint for UNCACHED performance
  uncached_results = run_load_test(diverse_queries, duration=600)
  endpoint_size = calculate_capacity(uncached_results, target_rps=500)

  # Then verify cached performance is even better
  cached_results = run_load_test(repetitive_queries, duration=300)
  print(f"Cached P95: {cached_results['p95']}ms (bonus performance)")
  ```

### Query set design

- Match your test query diversity to real traffic distribution (frequent and rare queries).
- Use actual queries from logs (anonymized).
- Include different query complexities.
- Test both cached and uncached scenarios and track the results separately.
- Test with expected filter combinations.
- Use the same parameters that you will use in production. For example, if you use hybrid search in production, include hybrid search queries. Use a similar `num_results` parameter as in production.
- Don't use queries that will never occur in production.

### Performance optimization

If latencies are too high, try the following:

1. Use OAuth service principals (not PATs) - 100ms improvement
2. Reduce `num_results` - Fetching 100 results is slower than 10
3. Optimize filters - Complex or overly restrictive filters slow down queries
4. Check embedding endpoint - Ensure it's not scaled to zero or has enough bandwidth

If you are hitting rate limits, try the following:

1. Increase endpoint capacity - Scale up your endpoint
2. Implement client-side rate limiting or spread queries in time
3. Use connection pooling - Reuse connections
4. Add retry logic - Use exponential backoff (already a part of the Python SDK)

## Additional resources

- [AI Search documentation](<../ai_search/_index.md>)
- [Query an AI Search Index](<../query_ai_search/_index.md>)
- [OAuth Authentication Setup](<../../23_Developers/oauth_m2m/_index.md>)
- [Model Serving Load Testing](<../../15_Machine_learning/what_is_load_test.md>)
