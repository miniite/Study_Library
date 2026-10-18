---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_limits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model Serving limits and regions

**Learn page** · `limits-and-quotas` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-limits)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Azure Databricks model serving limits, quotas, and region availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-limits](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article summarizes the limitations and region availability for Azure Databricks Model Serving and supported endpoint types.

## Resource and payload limits

Model Serving imposes default limits to ensure reliable performance. If you have feedback on these limits, reach out to your Databricks account team.

The limits in this section apply to custom model and [agent](<../13_Develop_agents/deploy_agent/_index.md>) endpoints only. For Foundation Model APIs and external model resource and payload limits, see [Foundation Model APIs rate limits and quotas](<../12_Unity_Gateway/limits/_index.md>).

### Custom models and agents

| Feature | Granularity | Limit |
| --- | --- | --- |
| Endpoints | Per workspace | 1000. Reach out to your Databricks account team to increase. |
| Queries per second (QPS) | Per endpoint | 300,000 using [route optimization](<route_optimization.md>). If 1024 concurrency is not enough, reach out to your Databricks account team to increase. |
| Queries per second (QPS) | Per workspace | 300,000 using [route optimization](<route_optimization.md>). 200 for non-route optimized, recommended only for small dev use-cases. |
| Provisioned concurrency | Per model | 1024 with [custom option](<create_manage_serving_endpoints/_index.md>) and [route optimization](<route_optimization.md>). Reach out to your Databricks account team to increase. |
| Provisioned concurrency | Per workspace | 4096. Reach out to your Databricks account team to increase. |
| Create/update operations | Per workspace | 50 in 5 minutes. |
| Payload size | Per request | 16 MB. For [agent](<../13_Develop_agents/deploy_agent/_index.md>) endpoints the limit is 4 MB. |
| Request/response size | Per request | Any request/response over 1 MB will not be logged. |
| Model execution duration | Per request | 597 seconds |
| CPU endpoint model memory usage | Per model instance | Depends on CPU workload type: `CPU` (4 GB), `CPU_MEDIUM` (8 GB), `CPU_LARGE` (16 GB). See [Custom models](<custom_models/_index.md>). |
| GPU endpoint model memory usage | Per endpoint | Depends on GPU type |
| Environment variables | Per served model | 50. Reach out to your Databricks account team to increase. |
| Overhead latency | Per request | Less than 20 milliseconds with [route optimization](<route_optimization.md>). |

## Networking and security limitations

- Model Serving endpoints are protected by [access control](<../26_Security_compliance/access_control/_index.md>) and respect networking-related ingress rules configured on the workspace, like IP allowlists and [Private Link](<../26_Security_compliance/serverless_private_link/_index.md>).
- Private connectivity (such as Azure Private Link) is only supported for model serving endpoints that use provisioned throughput or endpoints that serve custom models.
- By default, Model Serving does not support Private Link to external endpoints (like, Azure OpenAI). Support for this functionality is evaluated and implemented on a per-region basis. Reach out to your Azure Databricks account team for more information.
- Model Serving does not provide security patches to existing model images because of the risk of destabilization to production deployments. A new model image created from a new model version will contain the latest patches. Reach out to your Databricks account team for more information.

### Compliance security profile standards: CPU workloads

The following table lists the supported compliance security profile compliance standards for the custom Model Serving functionality on CPU workloads.

Note

These compliance standards require served containers to be built in the most recent 30 days. Databricks automatically rebuilds outdated containers on your behalf. However, if this automated job fails, an event log message like the following appears and provides guidance on how to ensure your endpoints stay within compliance requirements:

`"Databricks couldn't complete a scheduled compliance check for model $servedModelName. This can happen if the system can't apply a required update. To resolve, try relogging your model. If the issue persists, contact support@databricks.com."`

| Region | Location | HIPAA | HITRUST | PCI-DSS | IRAP | CCCS Medium (Protected B) | UK Cyber Essentials Plus |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `australiacentral` | AustraliaCentral |  |  |  |  |  |  |
| `australiacentral2` | AustraliaCentral2 |  |  |  |  |  |  |
| `australiaeast` | AustraliaEast | ✓ | ✓ | ✓ |  |  |  |
| `australiasoutheast` | AustraliaSoutheast |  |  |  |  |  |  |
| `brazilsouth` | BrazilSouth | ✓ | ✓ | ✓ |  |  |  |
| `canadacentral` | CanadaCentral | ✓ | ✓ | ✓ |  |  |  |
| `canadaeast` | CanadaEast |  |  |  |  |  |  |
| `centralindia` | CentralIndia | ✓ | ✓ | ✓ |  |  |  |
| `centralus` | CentralUS | ✓ | ✓ | ✓ |  |  |  |
| `chinaeast2` | ChinaEast2 |  |  |  |  |  |  |
| `chinaeast3` | ChinaEast3 |  |  |  |  |  |  |
| `chinanorth2` | ChinaNorth2 |  |  |  |  |  |  |
| `chinanorth3` | ChinaNorth3 |  |  |  |  |  |  |
| `eastasia` | EastAsia | ✓ | ✓ | ✓ |  |  |  |
| `eastus` | EastUS | ✓ | ✓ | ✓ |  |  |  |
| `eastus2` | EastUS2 | ✓ | ✓ | ✓ |  |  |  |
| `francecentral` | FranceCentral | ✓ | ✓ | ✓ |  |  |  |
| `germanywestcentral` | GermanyWestCentral | ✓ | ✓ | ✓ |  |  |  |
| `japaneast` | JapanEast | ✓ | ✓ | ✓ |  |  |  |
| `japanwest` | JapanWest |  |  |  |  |  |  |
| `koreacentral` | KoreaCentral | ✓ | ✓ | ✓ |  |  |  |
| `mexicocentral` | MexicoCentral |  |  |  |  |  |  |
| `northcentralus` | NorthCentralUS | ✓ | ✓ | ✓ |  |  |  |
| `northeurope` | NorthEurope | ✓ | ✓ | ✓ |  |  |  |
| `norwayeast` | NorwayEast |  |  |  |  |  |  |
| `qatarcentral` | QatarCentral |  |  |  |  |  |  |
| `southafricanorth` | SouthAfricaNorth |  |  |  |  |  |  |
| `southcentralus` | SouthCentralUS | ✓ | ✓ | ✓ |  |  |  |
| `southeastasia` | SoutheastAsia | ✓ | ✓ | ✓ |  |  |  |
| `southindia` | SouthIndia |  |  |  |  |  |  |
| `swedencentral` | SwedenCentral | ✓ | ✓ | ✓ |  |  |  |
| `switzerlandnorth` | SwitzerlandNorth | ✓ | ✓ | ✓ |  |  |  |
| `switzerlandwest` | SwitzerlandWest |  |  |  |  |  |  |
| `uaenorth` | UAENorth | ✓ | ✓ | ✓ |  |  |  |
| `uksouth` | UKSouth | ✓ | ✓ | ✓ |  |  | ✓ |
| `ukwest` | UKWest |  |  |  |  |  |  |
| `westcentralus` | WestCentralUS |  |  |  |  |  |  |
| `westeurope` | WestEurope | ✓ | ✓ | ✓ |  |  |  |
| `westindia` | WestIndia |  |  |  |  |  |  |
| `westus` | WestUS | ✓ | ✓ | ✓ |  |  |  |
| `westus2` | WestUS2 | ✓ | ✓ | ✓ |  |  |  |
| `westus3` | WestUS3 | ✓ | ✓ | ✓ |  |  |  |

## Foundation Model APIs limits

For detailed information about Foundation Model APIs, including resource and payload limits for foundation and external models, see [Foundation Model APIs rate limits and quotas](<../12_Unity_Gateway/limits/_index.md>).

## Region availability

Note

If you require an endpoint in an unsupported region, reach out to your Azure Databricks account team.

If your workspace is deployed in a region that supports model serving but is served by a [control plane](<../17_Architecture/high_level_architecture.md#architecture>) in an unsupported region, the workspace does not support model serving. If you attempt to use model serving in such a workspace, you will see in an error message stating that your workspace is not supported. Reach out to your Azure Databricks account team for more information.

For more information on regional availability of each Model Serving feature, see [Model serving features availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

For Databricks-hosted foundation model region availability, see  [Foundation models hosted on Databricks](<../12_Unity_Gateway/model_region_availability.md#azure-models>).
