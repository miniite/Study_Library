---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/load_test_agent_app/04_Benchmark_reference_run_on_synthet"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load test your Databricks Apps agent - Benchmark reference run on synthetic data

[← Manual setup](<03_Manual_setup.md>) · [overview ↑](<_index.md>) · section 4/4 of [Load test your Databricks Apps agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Load test your Databricks Apps agent to find the maximum queries per second (QPS) it can sustain before performance degrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section reports what an internal Azure Databricks benchmark run measured against a synthetic agent app, where every LLM call was mocked. It's a separate exercise from load testing your own agent: use it to see the shape of results you can expect and to get a rough starting point for sizing.

### What this run showed

- **Recommended starting point**: 2 workers on Medium compute, or 8 workers on Large.
- **More workers isn't always better.** On Medium, 2 workers (155.1 QPS) beat 4 workers (116.5 QPS) by ~33%. The mock workload is CPU-bound, so past 2 workers you hit CPU/memory contention that cancels out the extra parallelism. A real IO-bound agent that mostly waits on a model endpoint may scale further than this mock, so be sure to test your own agent.
- **Compute size**: Large delivered roughly 2.2x the throughput of Medium (278.0 vs 123.5 avg peak QPS).
- **Latency**: Large ran ~20% lower than Medium (~906 ms vs 1,180 ms p50), with TTFT ~1,100 ms on Large vs 1,720-1,820 ms on Medium.
- **Reliability**: the failure rate stayed at or near 0% for every configuration, even at 1,000 concurrent users.

Because the LLM was mocked (streaming simulated with fixed per-chunk delays), these are infrastructure-throughput numbers rather than end-to-end agent numbers. They measure how many requests the Databricks Apps FastAPI `AgentServer` can process in parallel, not the latency of a real model. A production agent that calls a live LLM endpoint sees lower QPS and higher latency, dominated by model response time. Your own numbers vary with agent complexity, payload size, tool calls, region, and the model endpoint you call. For accurate sizing, run a load test against your own agent.

The tabled results below show the full per-configuration breakdown.

### Test conditions

- **Reference run**: 5 identical rounds against 8 app configurations (4 Medium, 4 Large compute), each with a different uvicorn worker count.
- **Ramp**: 20 to 1,000 concurrent users, in steps of 20 users held for 10 seconds each (50 steps per configuration).
- **Mock agent**: streaming responses of roughly 95 chunks per request, simulating LLM token streaming.
- **Volume**: about 1.46 million total requests across all runs.

### Peak QPS by configuration

Peak QPS is averaged across the 5 runs.

| Compute size | Workers | Avg peak QPS | Peak range | Failure rate |
| --- | --- | --- | --- | --- |
| Medium | 2 | 155.1 | 137.0-166.6 | 0.0% |
| Medium | 4 | 116.5 | 112.6-121.8 | 0.1% |
| Medium | 6 | 111.9 | 102.6-117.5 | 0.0% |
| Medium | 8 | 110.3 | 108.3-112.1 | 0.0% |
| Large | 6 | 281.6 | 268.2-292.4 | 0.0% |
| Large | 8 | 268.2 | 265.8-271.0 | 0.0% |
| Large | 10 | 288.1 | 280.3-299.4 | 0.0% |
| Large | 12 | 274.2 | 269.4-278.8 | 0.0% |

Averaged by compute size:

| Compute size | Avg peak QPS | Avg QPS |
| --- | --- | --- |
| Medium | 123.5 | 45.5 |
| Large | 278.0 | 100.1 |

In this run, Large compute delivered roughly 2.2x the throughput of Medium compute.

## Troubleshooting

| Issue | Solution |
| --- | --- |
| Auth token expired mid-test | For tests longer than ~1 hour, switch from U2M to M2M OAuth by passing `--client-id` and `--client-secret` |
| Healthcheck fails | Verify the app is ACTIVE: `databricks apps get <name> --output json` |
| 0 QPS or no results | Check `load-test-runs/<run-name>/<label>/locust_output.log` for errors |
| Low QPS despite high user count | The app is saturated. Try more workers or larger compute. |
| High failure rate | The app is overloaded. Reduce `--max-users` or increase workers/compute. |
| Dashboard shows no ramp data | Verify `results_stats_history.csv` exists in each result subdirectory |

## Additional resources

- **Test with real LLM calls**: skip the mocking step and deploy your actual agent to measure end-to-end latency including LLM response time.
- **Tune worker count**: use the test matrix results to find the optimal worker count for your compute size.
- [Tutorial: Evaluate and improve an agent](<../evaluate_app/_index.md>) to measure accuracy, relevance, and safety alongside throughput.
- [Productionize your Databricks Apps agent](<../productionize_agent.md>) for the full production-readiness sequence, including AI Gateway.
