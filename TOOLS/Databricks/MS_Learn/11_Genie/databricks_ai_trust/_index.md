---
id: "TOOLS/Databricks/MS_Learn/11_Genie/databricks_ai_trust"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI assistive features trust and safety

**Learn page, split into 5 sections** · `faq` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust)

<!-- explainer:start -->
> **From Microsoft Learn** - How Databricks protects data you submit to AI assistive features such as Genie Code, Genie Agents, and Genie One.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks understands the importance of your data and the trust you place in us when you use our platform and Databricks AI assistive features. Databricks is committed to the highest standards of data protection, and has implemented rigorous measures to ensure information you submit to Databricks AI assistive features is protected.

- **Your data remains confidential.**
  - Databricks does not use data, prompts, or responses submitted to or output from these features to train generative foundation models that Databricks makes available for use by third parties.
  - Our model partners do not retain data you submit through these features, even for abuse monitoring. Our partner-powered AI assistive features use zero data retention endpoints from our model partners.
- **Protection from harmful output.** When using Azure OpenAI, Databricks also uses Azure OpenAI [content filtering](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/content-filter?tabs=python) to protect users from harmful content. When using Anthropic models, Databricks relies on Anthropic’s built-in safety mechanisms and additional hardening against harmful outputs as described in Anthropic’s safety documentation. In addition, Databricks has performed an extensive evaluation with thousands of simulated user interactions to ensure that the protections put in place to protect against harmful content, jailbreaks, insecure code generation, and use of third-party copyright content are effective.
- **Databricks uses only the data necessary to provide the service.** Data is sent only when you interact with Databricks AI assistive features, or as needed to provide the features. Databricks sends your prompt, relevant table metadata and values, errors, as well as input code or queries to help return more relevant results.
- **Data is protected in transit and at rest.** All traffic between Databricks and model partners is encrypted in transit with industry standard TLS encryption. Any data stored within an Azure Databricks workspace is AES-256 bit encrypted.
- **Databricks offers data residency controls.** Databricks AI assistive features are Designated Services and comply with data residency boundaries. For more details, see [Databricks Geos: Data residency](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos) and [Databricks Designated Services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services).

For more detail on how specific features handle your data, see the [privacy and security FAQs](#privacy-security).

## Sections (read in order)

1. [Data sent to the models](<01_Data_sent_to_the_models.md>)
2. [Storage and access](<02_Storage_and_access.md>)
3. [Code execution and accuracy](<03_Code_execution_and_accuracy.md>)
4. [Data residency and compliance](<04_Data_residency_and_compliance.md>)
5. [Databricks-hosted models](<05_Databricks_hosted_models.md>)
