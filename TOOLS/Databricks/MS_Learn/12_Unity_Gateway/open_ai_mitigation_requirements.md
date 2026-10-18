---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/open_ai_mitigation_requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/open-ai-mitigation-requirements"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenAI high risk use case mitigation requirements

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/open-ai-mitigation-requirements)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the mitigation requirements for OpenAI high risk use cases. You are responsible for implementing these requirements when using OpenAI models on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/open-ai-mitigation-requirements](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/open-ai-mitigation-requirements); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this page, learn about the mitigation requirements for OpenAI high risk use cases. You are responsible for implementing these requirements when using OpenAI models on Databricks

## Mitigation requirements

End users must implement the following requirements when using OpenAI for the following high-risk use cases:

| High-risk use case | Description | Mitigation |
| --- | --- | --- |
| Applications involving chat or conversations | Applications that enable users to interact with a conversational agent | Verify that such applications are grounded or topical meaning that users interacting with the application do not have unrestricted access to query the model with general inputs that generate unrestricted outputs. |
| Applications accessible to users outside your organization |  | Authenticate or monitor such users through one of the following mechanisms:   - Two factor or multi-factor authentication. - Logging of individual end user IDs for visibility and remediation. - Logging of individual IP addresses for visibility and remediation. |
| Applications involving code generation or transformation scenarios |  | - Conduct human review of any code before it is used in production. - Limit user-based risk by either restricting code generation to internal users or implementing client-side monitoring for misuse. |
| Applications enabling image inputs |  | You are required to ensure that such inputs are restricted to low risk and topical images. |
