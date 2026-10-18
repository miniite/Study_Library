---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/compliance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/compliance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation Model APIs compliance and security

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/compliance)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about compliance standards and security profile support for Databricks Foundation Model APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/compliance](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/compliance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the compliance standards and security profile support for Databricks Foundation Model APIs.

Databricks Foundation Model APIs support various compliance standards to meet enterprise security and regulatory requirements. The availability of these standards can vary by region and deployment mode: pay-per-token or provisioned throughput.

## Compliance standards support: Pay-per-token

**Pay-per-token** workloads support the full range of compliance standards available for Model Serving:

- HIPAA compliance across all regions.
- Additional compliance standards (PCI-DSS, FedRAMP, IRAP, CCCS, UK Cyber Essentials Plus) in supported regions.
  - See [Compliance security profile](<../26_Security_compliance/security_profile.md>) for the available compliance standards. Each standard has its own page that lists the regions and features it supports.
- Available for customers with the Compliance Security Profile enabled, including when a compliance standard is selected.

## Compliance standards support: Provisioned throughput

**Provisioned throughput** workloads support the full range of compliance standards available for Model Serving:

- HIPAA compliance across all regions.
- Additional compliance standards (PCI-DSS, FedRAMP, IRAP, CCCS, UK Cyber Essentials Plus) in supported regions.
- Recommended for all workloads that require compliance certifications beyond HIPAA.

Note

These compliance standards require served containers to be built in the most recent 30 days. Databricks automatically rebuilds outdated containers on your behalf. However, if this automated job fails, an event log message like the following appears:

`"Databricks couldn't complete a scheduled compliance check for model $servedModelName. This can happen if the system can't apply a required update. To resolve, try relogging your model. If the issue persists, contact support@databricks.com."`

## Data processing and residency

The region and corresponding geography where your Foundation Model API requests are processed depends on your workspace region and the specific model being used:

- As part of providing the Foundation Model APIs, Databricks might process your data outside of the region where your data originated, but not outside of the relevant [geographical location](https://azure.microsoft.com/explore/global-infrastructure/data-residency/#overview).
- If your workspace is in a Model Serving region but not a US or EU region, your workspace must be enabled for [cross-Geo data processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing).
- See [Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) for geographic areas that process pay-per-token and provisioned throughput workloads.

## Regional model availability

Certain models have regional restrictions based on compliance and infrastructure requirements.

The following table summarizes region availability limitations for pay-per-token endpoints:

| Region | Models | Details |
| --- | --- | --- |
| US-only models | The following models are supported only in Foundation Model APIs pay-per-token supported US regions:   - Anthropic Claude Sonnet 5 - BGE Large (En) | Anthropic Claude Sonnet 5 is available in other supported Model Serving regions, including EU regions and `japaneast`, when you enable cross-Geo data processing. |
| EU and US models | The following models are available in [pay-per-token EU and US supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).   - Anthropic Claude Fable 5.1 - Anthropic Claude Fable 5 - Anthropic Claude Opus 4.5 | If your workspace is not in an EU or US region but is in a supported Model Serving region, you can enable cross-Geo data processing to access these models. Workspaces in `japaneast` must enable cross-Geo data processing to access these models. |
| EU, US, and Australia models | The following models are available in [pay-per-token EU and US supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving) and in `australiaeast`:   - Anthropic Claude Opus 4.6 | If your workspace is not in an EU, US, or Australia region but is in a supported Model Serving region, you can enable cross-Geo data processing to access these models. |
| EU, US, Japan, and Australia models | The following models are available in [pay-per-token EU and US supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving), in `japaneast`, and in `australiaeast`:   - Anthropic Claude Opus 5 - Anthropic Claude Opus 4.8 - Anthropic Claude Opus 4.7 - Anthropic Claude Sonnet 4.6 - Anthropic Claude Sonnet 4.5 - Anthropic Claude Haiku 4.5 | If your workspace is not in an EU, US, Japan, or Australia region but is in a supported Model Serving region, you can enable cross-Geo data processing to access these models. |

## Security best practices

To restrict which Databricks-hosted foundation models your organization can invoke, see [foundation model Unity Catalog permissions](<model_uc_permissions.md>).

| Topic | Details |
| --- | --- |
| Access control | - Foundation Model API endpoints are protected by workspace-level access controls. - Only workspace admins can modify governance settings for Foundation Model APIs endpoints. - Endpoints respect networking-related ingress rules configured on the workspace. |
| Network security | - Endpoints respect IP allowlists and [Private Link](<../26_Security_compliance/serverless_private_link/_index.md>) configurations. - Private connectivity (such as Azure Private Link) is only supported for model serving endpoints that use provisioned throughput or endpoints that serve custom models. |
| Container security | - Model Serving does not provide security patches to existing model images to avoid destabilization of production deployments. - New model images created from new model versions will contain the latest patches. - Containers are automatically rebuilt every 30 days for compliance requirements. |

## Additional resources

- [Foundation Model APIs overview](<foundation_model_apis.md>)
- [Foundation Model APIs rate limits and quotas](<limits/_index.md>)
- [Model Serving limits and regions](<../15_Machine_learning/model_serving_limits.md>)
- [Databricks Geos](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos)
- [Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services)
