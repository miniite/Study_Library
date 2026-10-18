---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality/05_Step_5_Query_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search retrieval quality guide - Step 5: Query optimization

[← Step 4: Improve data preparation](<04_Step_4_Improve_data_preparation.md>) · [Step 6: Advanced prompting techniques →](<06_Step_6_Advanced_prompting_techniqu.md>) · section 5/7 of [AI Search retrieval quality guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Improve Databricks AI Search retrieval quality for RAG, search, and matching using hybrid search, metadata filtering, reranking, and better data preparation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Query expansion

Generate multiple query variations to improve recall. See [LangChain guide](https://python.langchain.com/v0.1/docs/use_cases/query_analysis/techniques/expansion/).

**Impact**: Improves **recall** by finding documents with different terminology.

```python
# Use LLM to expand query with synonyms and related terms
def expand_query(user_query):
    prompt = f"""Generate 3 variations of this search query including synonyms:
    Query: {user_query}
    Return only the variations, one per line."""

    variations = llm.generate(prompt).split('\n')

    # Search with original + variations
    all_results = []
    for query in [user_query] + variations:
        results = index.similarity_search(query_text=query, num_results=10)
        all_results.extend(results)

    # Deduplicate and return
    return deduplicate_results(all_results)
```

**Example**: "car maintenance" also searches "automobile repair", "vehicle servicing", "auto maintenance"

For more techniques, see:

- [Advanced query expansion techniques](https://blog.langchain.com/query-transformations/)
- [Multi-query retriever implementation](https://python.langchain.com/docs/how_to/MultiQueryRetriever/)

### Query reformulation

For complex queries, break down or rephrase. See [OpenAI RAG strategies](https://blog.langchain.com/applying-openai-rag/).

- Multi-hop questions → Sequential searches
- Ambiguous queries → Multiple specific searches
- See [Decomposition techniques](https://python.langchain.com/v0.1/docs/use_cases/query_analysis/techniques/decomposition/)
