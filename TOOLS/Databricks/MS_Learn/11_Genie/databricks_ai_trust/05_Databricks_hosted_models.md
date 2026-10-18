---
id: "TOOLS/Databricks/MS_Learn/11_Genie/databricks_ai_trust/05_Databricks_hosted_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI assistive features trust and safety - Databricks-hosted models

[← Data residency and compliance](<04_Data_residency_and_compliance.md>) · [overview ↑](<_index.md>) · section 5/5 of [Databricks AI assistive features trust and safety](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - How Databricks protects data you submit to AI assistive features such as Genie Code, Genie Agents, and Genie One.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### How do AI assistive features work with Databricks-hosted models?

When partner-powered AI features are disabled, AI assistive features use Databricks-hosted models, which are entirely Databricks-selected and Databricks-managed. Databricks uses open-source models that are available for commercial use, such as OpenAI GPT OSS.

The following diagram provides an overview of how a Databricks-hosted model powers Databricks AI-powered features such as Quick Fix.

![Diagram of the workflow for Genie Code powered by a Databricks-hosted model.](<../../_media/db_hosted_model_c373e7_509876.png>)

1. A user executes a notebook cell, which results in an error.
2. Databricks attaches metadata to a request and sends it to a Databricks-hosted large-language model (LLM).
   All data is encrypted at rest. Customers can use a customer-managed key (CMK).
3. The Databricks-hosted model responds with the suggested code edits to fix the error, which is displayed to the user.
