---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs

**Learn page, split into 54 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the state-of-the-art open models that are supported by [Databricks Foundation Model APIs](<../foundation_model_apis.md>).

Note

See [Model availability by region](<../model_region_availability.md>) for region availability of these models and the supported feature areas.

Note

On Azure Databricks, OpenAI and Google Gemini models, along with Zhipu AI GLM 5.3, GLM 5.3 Flash, and GLM 5.2 (legacy), Moonshot AI Kimi K3, Thinking Machine Labs Inkling, DeepSeek V4.1 Flash and V4 Flash, and OpenJev (Qwen3.5 4B) are available through ADI Services, provided by Databricks. For setup and access, see [ADI Services](https://docs.databricks.com/adi).

You can send query requests to these models through Unity Gateway using their model service names (`system.ai.<model>`), or using the pay-per-token endpoints available in your Databricks workspace. See [Use foundation models](<../score_foundation_models/_index.md>) and [pay-per-token supported models table](<../foundation_model_apis.md#token-foundation-apis>) for the names of the model endpoints to use.

In addition to supporting models in pay-per-token mode, Foundation Model APIs also offers provisioned throughput mode. Databricks recommends provisioned throughput for production workloads. This mode supports all models of a model architecture family, including the fine-tuned and custom pre-trained models supported in pay-per-token mode. See [Provisioned throughput Foundation Model APIs](<../foundation_model_apis.md#throughput>) for the list of supported architectures.

You can interact with these supported models using the [AI Playground](<../../13_Develop_agents/ai_playground.md>).

For OpenAI, Google Gemini, and Anthropic models, the context window and maximum output tokens match the values published by the respective model provider.

## Sections (read in order)

1. [Google Gemini 4 Argon](<01_Google_Gemini_4_Argon.md>)
2. [OpenAI GPT-6.1 Sol](<02_OpenAI_GPT_6_1_Sol.md>)
3. [OpenAI GPT-6 Sol](<03_OpenAI_GPT_6_Sol.md>)
4. [OpenAI GPT-6 Luna](<04_OpenAI_GPT_6_Luna.md>)
5. [OpenAI GPT-5.5 Pro](<05_OpenAI_GPT_5_5_Pro.md>)
6. [OpenAI GPT-5.5](<06_OpenAI_GPT_5_5.md>)
7. [OpenAI GPT-5.4 mini](<07_OpenAI_GPT_5_4_mini.md>)
8. [OpenAI GPT-5.4 nano](<08_OpenAI_GPT_5_4_nano.md>)
9. [OpenAI GPT-5.3 Codex](<09_OpenAI_GPT_5_3_Codex.md>)
10. [OpenAI GPT-5.2](<10_OpenAI_GPT_5_2.md>)
11. [OpenAI GPT-5.1](<11_OpenAI_GPT_5_1.md>)
12. [OpenAI GPT-5 mini](<12_OpenAI_GPT_5_mini.md>)
13. [Google Gemini 3.8 Flash](<13_Google_Gemini_3_8_Flash.md>)
14. [Google Gemini 3.7 Flash](<14_Google_Gemini_3_7_Flash.md>)
15. [Google Gemini 3.6 Flash](<15_Google_Gemini_3_6_Flash.md>)
16. [Google Gemini 3.5 Flash](<16_Google_Gemini_3_5_Flash.md>)
17. [Google Gemini 3.5 Flash Lite](<17_Google_Gemini_3_5_Flash_Lite.md>)
18. [Google Gemini 3.1 Pro Preview](<18_Google_Gemini_3_1_Pro_Preview.md>)
19. [Google Gemini 3.1 Flash Image](<19_Google_Gemini_3_1_Flash_Image.md>)
20. [Google Gemini 3.1 Flash Lite](<20_Google_Gemini_3_1_Flash_Lite.md>)
21. [Google Gemini 3 Pro Image](<21_Google_Gemini_3_Pro_Image.md>)
22. [Google Gemini 3 Flash](<22_Google_Gemini_3_Flash.md>)
23. [OpenJev (Qwen3.5 4B)](<23_OpenJev_Qwen3_5_4B.md>)
24. [Alibaba Cloud Qwen3.5 122B A10B](<24_Alibaba_Cloud_Qwen3_5_122B_A10B.md>)
25. [Alibaba Cloud Qwen3-Embedding-0.6B](<25_Alibaba_Cloud_Qwen3_Embedding_0_6B.md>)
26. [Alibaba Cloud Qwen3-Next 80B A3B Instruct](<26_Alibaba_Cloud_Qwen3_Next_80B_A3B_I.md>)
27. [Zhipu AI GLM 5.3](<27_Zhipu_AI_GLM_5_3.md>)
28. [Zhipu AI GLM 5.3 Flash](<28_Zhipu_AI_GLM_5_3_Flash.md>)
29. [Zhipu AI GLM 5.2 (legacy)](<29_Zhipu_AI_GLM_5_2_legacy.md>)
30. [Moonshot AI Kimi K3](<30_Moonshot_AI_Kimi_K3.md>)
31. [DeepSeek V4.1 Flash](<31_DeepSeek_V4_1_Flash.md>)
32. [DeepSeek V4 Flash (0731)](<32_DeepSeek_V4_Flash_0731.md>)
33. [Google Gemma 3 12B](<33_Google_Gemma_3_12B.md>)
34. [Meta Llama 4 Maverick](<34_Meta_Llama_4_Maverick.md>)
35. [Meta Llama 3.3 70B Instruct](<35_Meta_Llama_3_3_70B_Instruct.md>)
36. [Meta Llama 3.1 8B Instruct](<36_Meta_Llama_3_1_8B_Instruct.md>)
37. [Anthropic Claude Haiku 5.5](<37_Anthropic_Claude_Haiku_5_5.md>)
38. [Anthropic Claude Haiku 4.5](<38_Anthropic_Claude_Haiku_4_5.md>)
39. [Anthropic Claude Sonnet 5.5](<39_Anthropic_Claude_Sonnet_5_5.md>)
40. [Anthropic Claude Sonnet 5](<40_Anthropic_Claude_Sonnet_5.md>)
41. [Anthropic Claude Sonnet 4.6](<41_Anthropic_Claude_Sonnet_4_6.md>)
42. [Anthropic Claude Sonnet 4.5](<42_Anthropic_Claude_Sonnet_4_5.md>)
43. [Anthropic Claude Fable 5.1](<43_Anthropic_Claude_Fable_5_1.md>)
44. [Anthropic Claude Fable 5](<44_Anthropic_Claude_Fable_5.md>)
45. [Anthropic Claude Opus 5.5](<45_Anthropic_Claude_Opus_5_5.md>)
46. [Anthropic Claude Opus 5](<46_Anthropic_Claude_Opus_5.md>)
47. [Anthropic Claude Opus 4.8](<47_Anthropic_Claude_Opus_4_8.md>)
48. [Anthropic Claude Opus 4.7](<48_Anthropic_Claude_Opus_4_7.md>)
49. [Anthropic Claude Opus 4.6](<49_Anthropic_Claude_Opus_4_6.md>)
50. [Anthropic Claude Opus 4.5](<50_Anthropic_Claude_Opus_4_5.md>)
51. [Anthropic Claude Opus 4.1](<51_Anthropic_Claude_Opus_4_1.md>)
52. [Thinking Machine Labs Inkling](<52_Thinking_Machine_Labs_Inkling.md>)
53. [GTE Large (En)](<53_GTE_Large_En.md>)
54. [BGE Large (En)](<54_BGE_Large_En.md>)
