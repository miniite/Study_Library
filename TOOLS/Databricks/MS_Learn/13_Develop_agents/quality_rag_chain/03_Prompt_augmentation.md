---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_rag_chain/03_Prompt_augmentation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve RAG chain quality - Prompt augmentation

[← Retrieval](<02_Retrieval.md>) · [LLM →](<04_LLM.md>) · section 3/5 of [Improve RAG chain quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - The article describes the data pipeline and the steps for processing data for retrieval augmented generation (RAG).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Prompt augmentation is the step where the user query is combined with the retrieved information and instructions in a prompt template to guide the language model toward generating high-quality responses. Iterating on this template to optimize the prompt provided to the LLM (AKA *prompt engineering*) is required to ensure that the model is guided to produce accurate, grounded, and coherent responses.

There are entire [guides to prompt engineering](https://www.promptingguide.ai/), but here are some considerations to keep in mind when you're iterating on the prompt template:

1. Provide examples
   - Include examples of well-formed queries and their corresponding ideal responses within the prompt template itself ([few-shot learning](https://arxiv.org/abs/2005.14165)). This helps the model understand the desired format, style, and content of the responses.
   - One useful way to come up with good examples is to identify types of queries your chain struggles with. Create gold-standard responses for those queries and include them as examples in the prompt.
   - Ensure that the examples you provide are representative of user queries you anticipate at inference time. Aim to cover a diverse range of expected queries to help the model generalize better.
2. Parameterize your prompt template
   - Design your prompt template to be flexible by parameterizing it to incorporate additional information beyond the retrieved data and user query. This could be variables such as current date, user context, or other relevant metadata.
   - Injecting these variables into the prompt at inference time can enable more personalized or context-aware responses.
3. Consider Chain-of-Thought prompting
   - For complex queries where direct answers aren't readily apparent, consider [Chain-of-Thought (CoT) prompting](https://arxiv.org/abs/2201.11903). This prompt engineering strategy breaks down complicated questions into simpler, sequential steps, guiding the LLM through a logical reasoning process.
   - By prompting the model to “think through the problem step-by-step,” you encourage it to provide more detailed and well-reasoned responses, which can be particularly effective for handling multi-step or open-ended queries.
4. Prompts may not transfer across models
   - Recognize that prompts often do not transfer seamlessly across different language models. Each model has its own unique characteristics where a prompt that works well for one model may not be as effective for another.
   - Experiment with different prompt formats and lengths, refer to online guides (such as [OpenAI Cookbook](https://cookbook.openai.com/) or [Anthropic cookbook](https://github.com/anthropics/anthropic-cookbook)), and be prepared to adapt and refine your prompts when switching between models.
