---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_genie_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-genie-code"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model serving observability with Genie Code

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-genie-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Genie Code to diagnose issues, analyze performance, and get guidance for your model serving endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-genie-code](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-genie-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This article describes how Genie Code can help you diagnose issues, analyze performance, and get guidance for your model serving endpoints.

## Requirements

To use Genie Code for model serving observability, your workspace needs the following:

- Partner-powered AI features enabled for both the account and workspace. See [Partner-powered AI features](<../11_Genie/partner_powered.md>).
- Your workspace must be in a supported region. Genie Code is a [Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) that uses Geos to manage data residency. See [Geo availability of Genie Code features](<../11_Genie/genie_code.md#geo-availability>).

Note

Genie Code currently only supports custom model serving endpoints.

## What can Genie Code help with?

When you use Genie Code on a model serving endpoint page, it becomes an observability companion for model serving. It can analyze endpoint health, diagnose deployment failures, investigate latency issues, and provide best practice guidance — all from the Genie Code pane.

![Genie Code pane on an endpoint page](<../_media/genie_code_endpoint_pane_bee6e9_971c37.png>)

Genie Code is a read-only advisor in this mode. It can inspect your endpoints and provide recommendations, but it can't modify configurations or deployments. It has clear, step-by-step instructions and links to documentation so you can make changes yourself.

## Get started

To get started:

1. Go to a model serving endpoint page.
2. Click ![Sparkle genie code icon.](<../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) to open the Genie Code pane.
3. Enter a prompt describing what you need help with. For example, "Check the health of this endpoint" or "Why is my latency so high?"

## Capabilities

### Health checks and diagnostics

Genie Code can analyze your endpoint's status and configuration to identify potential issues:

- Check endpoint health and deployment states.
- Review configuration against best practices.
- Assess scaling and resource utilization.

### Troubleshooting and analysis

Genie Code can help resolve issues with your endpoints:

- Diagnose deployment failures using build logs, events, and endpoint state.
- Investigate high latency or timeout issues using metrics, events, and inference table data.
- Analyze error patterns from service logs and inference tables.
- Identify misconfigurations or resource constraints.
- Compare current and pending configurations with risk assessment.

### Guidance and best practices

Genie Code has recommendations based on your endpoint's configuration:

- Recommend optimal scaling configurations for production and development workloads.
- Explain endpoint states and transitions.
- Guide you on monitoring and observability setup.
- Search Azure Databricks documentation and provide links to relevant articles.

## Use cases

Try these prompts to get started:

- Health checks:
  - "Check the health of this endpoint."
  - "Is my endpoint configured correctly?"
  - "Review my endpoint's scaling configuration."
- Deployment failures:
  - "/diagnose" or "Why did my deployment fail?"
  - "Help me fix deployment errors."
  - "My endpoint is stuck in a pending state."
- Latency debugging:
  - "Why is my latency so high?"
  - "Analyze the latency spike from this morning."
  - "Show me the performance metrics for the last 24 hours."
- Configuration review:
  - "What changed in my pending configuration?"
  - "Is my concurrency setting appropriate for production?"
  - "Show me my inference table configuration."
- Request history:
  - "Show me recent requests to this endpoint."
  - "What errors are my users hitting?"
  - "Analyze error patterns from the last week."

## Additional resources

- [Genie Code](<../11_Genie/genie_code.md>)
- [Genie Code features and capabilities](<../11_Genie/features_capabilities.md>)
- [Monitor model quality and endpoint health](<monitor_diagnose_endpoints.md>)
- [Debugging guide for Model Serving](<model_serving_debug/_index.md>)
- [Optimize Model Serving endpoints for production](<production_optimization/_index.md>)
