---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/retrieval_quality/02_Step_2_Implement_metadata_filterin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Search retrieval quality guide - Step 2: Implement metadata filtering

[← Prerequisites: Establish evaluation framework](<01_Prerequisites_Establish_evaluation.md>) · [Step 3: Add reranking →](<03_Step_3_Add_reranking.md>) · section 2/7 of [AI Search retrieval quality guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Improve Databricks AI Search retrieval quality for RAG, search, and matching using hybrid search, metadata filtering, reranking, and better data preparation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality](https://learn.microsoft.com/en-us/azure/databricks/ai-search/retrieval-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**This is your biggest lever for retrieval quality.**

Filtering dramatically reduces search space and improves both precision and recall.

**Impact on metrics**:

- Dramatically improves **precision** by eliminating irrelevant results.
- Improves **recall** within the filtered subset.
- Can reduce search space by 90%+.

### Examples

- **Technical documentation**: Filter by product version, component, or module.
- **Car manuals**: Filter by make, model, year.
- **Customer support**: Filter by product line, region, issue category.

### Implementation

```python
# AI Search with metadata filtering
results = index.similarity_search(
    query_text="brake system maintenance",
    filters='make = "Toyota" AND model = "Camry" AND year = 2023',
    num_results=10
)
```

### Dynamic filter selection

**Programmatic approach**:

```python
# Parse query for filter criteria
def extract_filters(user_query):
    filter_parts = []
    if "Toyota" in user_query:
        filter_parts.append('make = "Toyota"')
    if "2023" in user_query:
        filter_parts.append('year = 2023')
    return " AND ".join(filter_parts) if filter_parts else None
```

**Agent-based filtering with Databricks**:

```python
from databricks_langchain import VectorSearchRetrieverTool

# Create the AI Search tool
vector_search_tool = VectorSearchRetrieverTool(
    index_name="catalog.schema.car_manuals_index",
    # Optional: specify columns to return
    columns=["content", "make", "model", "year", "chunk_id"],
    # Optional: set number of results
    num_results=10,
    # Optional: use hybrid (keyword + vector) search
    query_type="HYBRID",
    # Enable LLM-generated filters based on the agent's understanding of the query
    dynamic_filter=True,
)

# The tool automatically handles filter generation based on the agent's understanding
# Agent analyzes "brake issues in my 2023 Toyota Camry" and generates appropriate filters

# For LangChain agents:
from langchain.agents import create_react_agent

agent = create_react_agent(
    tools=[vector_search_tool],
    llm=your_llm,
    prompt=your_prompt
)
```

The agent automatically:

1. Extracts relevant entities from the query.
2. Generates appropriate SQL-like filter strings.
3. Executes the search with both semantic understanding and precise filtering.

**Impact**: Can reduce search space by 90%+ while improving relevance.
