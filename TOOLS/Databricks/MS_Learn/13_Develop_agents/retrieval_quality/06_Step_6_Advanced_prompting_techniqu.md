---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality/06_Step_6_Advanced_prompting_techniqu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search retrieval quality guide - Step 6: Advanced prompting techniques

[← Step 5: Query optimization](<05_Step_5_Query_optimization.md>) · [Step 8: Fine-tune embedding models →](<07_Step_8_Fine_tune_embedding_models.md>) · section 6/7 of [AI Search retrieval quality guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Improve Databricks AI Search retrieval quality for RAG, search, and matching using hybrid search, metadata filtering, reranking, and better data preparation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Prompt optimization

Use automatic prompt optimization techniques like MIPROv2 or GEPA (available in [DSPy](https://www.databricks.com/blog/dspy-databricks)) to improve your prompts used for data preparation, query rewriting, or anywhere in your retrieval system. [Knowledge Assistant](<../knowledge_assistant/_index.md>) and [Supervisor Agent](<../multi_agent_supervisor/_index.md>) incorporate GEPA for large performance improvements at low cost. See [Building state-of-the-art enterprise agents 90x cheaper with automated prompt optimization](https://www.databricks.com/blog/building-state-art-enterprise-agents-90x-cheaper-automated-prompt-optimization).

For more information, see [Reflective Prompt Evolution with GEPA](https://dspy.ai/tutorials/gepa_ai_program/).

## Step 7: Adaptive retrieval strategies

### React agent pattern

Build agents that can intelligently orchestrate retrieval:

- Agent reasons about whether retrieval is needed.
- Can reformulate queries based on initial results.
- Combines retrieval with other tools (calculators, APIs, etc.).
- Retry failed retrievals with modified queries.
- Implement using [Custom Agents](<../agents.md>).

### Agentic retrieval examples

```python
# Agent decides when to search and what filters to apply
# Based on conversation context and user intent
agent = create_agent(
    tools=[vector_search_tool, calculator, web_search],
    instructions="Retrieve relevant docs only when needed, apply appropriate filters"
)
```
