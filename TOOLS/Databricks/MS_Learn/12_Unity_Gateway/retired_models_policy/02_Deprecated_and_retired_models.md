---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/retired_models_policy/02_Deprecated_and_retired_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI models maintenance policy - Deprecated and retired models

[← Model lifecycle policy](<01_Model_lifecycle_policy.md>) · [overview ↑](<_index.md>) · section 2/2 of [AI models maintenance policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn about the Databricks model deprecation and retirement policy for Foundation Model APIs and Batch Inference with ai\_query offerings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/retired-models-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections list models that are deprecated (no longer recommended for new workloads) or retired (end-of-life and no longer available). Retirement dates for deprecated models are announced at least one month in advance.

### Foundation Model APIs retirements

The following table shows model retirements, their retirement dates, and recommended replacement models to use for Foundation Model APIs pay-per-token and provisioned throughput serving workloads. Databricks recommends that you migrate your applications to use replacement models before the indicated retirement date.

Note

OpenAI and Google Gemini models, along with Zhipu AI GLM 5.3, GLM 5.3 Flash, and GLM 5.2 (legacy), Moonshot AI Kimi K3, Thinking Machine Labs Inkling, and DeepSeek V4 Flash, are only available through [ADI Services](https://docs.databricks.com/adi), provided by Databricks.

| [Partner model](#partner-retire) | Retirement date | Recommended replacement model |
| --- | --- | --- |
| Anthropic Claude Sonnet 4 | **Pay-per-token:** October 9, 2026 | Claude Sonnet 4.6 |
| OpenAI GPT-5.1 Codex Max | **Pay-per-token:** July 16, 2026 | OpenAI GPT-5.5 |
| OpenAI GPT-5.1 Codex Mini | **Pay-per-token:** July 16, 2026 | OpenAI GPT-5.4 Codex Mini |
| OpenAI GPT-5.2 Codex | **Pay-per-token:** July 16, 2026 | OpenAI GPT-5.5 |
| Anthropic Claude 3.7 Sonnet | **Pay-per-token:** April 12, 2026 | Use the latest Claude Sonnet model |
| Gemini 2.5 Flash | **Pay-per-token:** October 2, 2026 **Provisioned throughput:** October 2, 2026 | Gemini 3.1 Pro or Gemini 3.5 Flash |
| Gemini 2.5 Pro | **Provisioned throughput:** October 2, 2026 | Gemini 3.1 Pro or Gemini 3.5 Flash |
| Gemini 3 Pro | **Provisioned throughput:** March 26, 2026 | Gemini 3.1 Pro. To allow more time for migration, between March 26, 2026 and June 7, 2026, API calls to Gemini 3 Pro will be temporarily redirected to Gemini 3.1 Pro. The pricing for both models is identical. |

| Open model | Retirement date | Recommended replacement model |
| --- | --- | --- |
| DeepSeek V4 Flash (0731) | **Pay-per-token:** November 5, 2026 | DeepSeek V4.1 Flash |
| Thinking Machine Labs Inkling | **Pay-per-token:** October 30, 2026 | GLM 5.3 or Kimi K3 |
| DeepSeek V4 Pro (0813) | **Pay-per-token:** October 30, 2026 | DeepSeek V4.1 Flash |
| Kimi K2.7 | **Pay-per-token:** October 30, 2026 | Kimi K3 |
| Meta Llama 3.1 405B | **Pay-per-token:** February 15, 2026 **Provisioned throughput:** May 15, 2026 | OpenAI GPT OSS 120B |
| DBRX / DBRX Instruct | **Pay-per-token:** April 30, 2025 **Provisioned throughput:** December 19, 2025 | **Pay-per-token:** Meta-Llama-4-Maverick **Provisioned throughput:** Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| Mixtral 8x7B / Mixtral-8x7B Instruct | **Pay-per-token:** April 30, 2025 **Provisioned throughput:** February 27, 2026 | **Pay-per-token:** Meta-Llama-4-Maverick **Provisioned throughput:** Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| Meta Llama 3 (70B) | **Pay-per-token:** July 23, 2024 (Meta-Llama-3-70B-Instruct); December 11, 2024 (Meta-Llama-3.1-70B-Instruct) **Provisioned throughput:** February 27, 2026 | **Pay-per-token:** Meta-Llama-4-Maverick **Provisioned throughput:** Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| Meta Llama 3 8B | **Provisioned throughput:** February 27, 2026 | Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| Meta Llama 2 70B / Meta-Llama-2-70B-Chat | **Pay-per-token:** October 30, 2024 **Provisioned throughput:** February 27, 2026 | **Pay-per-token:** Meta-Llama-4-Maverick **Provisioned throughput:** Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| Meta Llama 2 13B | **Provisioned throughput:** February 27, 2026 | Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| Meta Llama 2 7B | **Provisioned throughput:** February 27, 2026 | Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| Mistral 7B | **Provisioned throughput:** February 27, 2026 | Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| MPT 30B / MPT 30B Instruct | **Pay-per-token:** August 30, 2024 **Provisioned throughput:** December 19, 2025 | **Pay-per-token:** Meta-Llama-4-Maverick **Provisioned throughput:** Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |
| MPT 7B / MPT 7B Instruct | **Pay-per-token:** August 30, 2024 **Provisioned throughput:** December 19, 2025 | **Pay-per-token:** Meta-Llama-4-Maverick **Provisioned throughput:** Comparable model on the same offering, like Llama 3.2, 3.3, or 4 model of similar size. |

If you require long-term support for a specific model version, Databricks recommends using Foundation Model APIs [provisioned throughput](<../foundation_model_apis.md#throughput>) for your serving workloads.

## Find workloads that use retired models

Use the following query to find workloads that are using deprecated models and identify their owners.

```sql
SELECT
   eu.requester,
   se.endpoint_name,
   se.entity_name,
   COUNT(*) AS request_count,
   SUM(eu.input_token_count) AS total_input_tokens,
   SUM(eu.output_token_count) AS total_output_tokens,
   MIN(eu.request_time) AS first_request,
   MAX(eu.request_time) AS last_request
 FROM system.serving.endpoint_usage eu
 JOIN system.serving.served_entities se
   ON eu.served_entity_id = se.served_entity_id
 WHERE LOWER(se.entity_name) LIKE '%<retired-model-name>%'
 GROUP BY eu.requester, se.endpoint_name, se.entity_name
 ORDER BY request_count DESC
```
