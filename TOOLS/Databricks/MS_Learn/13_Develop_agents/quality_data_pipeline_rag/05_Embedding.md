---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_data_pipeline_rag/05_Embedding"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build an unstructured data pipeline for RAG - Embedding

[← Chunking](<04_Chunking.md>) · [overview ↑](<_index.md>) · section 5/5 of [Build an unstructured data pipeline for RAG](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to build an unstructured data pipeline for AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Diagram of how data chunks are vectorized based on semantic meaning.](<../../_media/embedding_model_diagram_f50996_030e39.png>)

After chunking your data, the next step is to convert the text chunks into a vector representation using an embedding model. An embedding model converts each text chunk into a vector representation that captures its semantic meaning. By representing chunks as dense vectors, embeddings allow fast and accurate retrieval of the most relevant chunks based on their semantic similarity to a retrieval query. The retrieval query will be transformed at query time using the same embedding model used to embed chunks in the data pipeline.

When selecting an embedding model, consider the following factors:

- **Model choice:** Each embedding model has nuances, and the available benchmarks may not capture the specific characteristics of your data. It's crucial to select a model that has been trained on similar data. It may also be beneficial to explore any available embedding models that are designed for specific tasks. Experiment with different off-the-shelf embedding models, even those that may be lower-ranked on standard leaderboards like [MTEB](https://huggingface.co/spaces/mteb/leaderboard). Some examples to consider:
  - [GTE-Large-v1.5](https://huggingface.co/Alibaba-NLP/gte-large-en-v1.5)
  - [OpenAI's text-embedding-ada-002, text-embedding-large, and text-embedding-small](https://platform.openai.com/docs/guides/embeddings)
- **Max tokens:** Know the maximum token limit for your chosen embedding model. If you pass chunks that exceed this limit, they will be truncated, potentially losing important information. For example, [bge-large-en-v1.5](https://huggingface.co/BAAI/bge-large-en-v1.5) has a maximum token limit of 512.
- **Model size:** Larger embedding models generally perform better but require more computational resources. Based on your specific use case and available resources, you will need to balance performance and efficiency.
- **Fine-tuning:** If your RAG application deals with domain-specific language (such as internal company acronyms or terminology), consider fine-tuning the embedding model on domain-specific data. This can help the model better capture the nuances and terminology of your particular domain and can often lead to improved retrieval performance.

## Indexing and storage

The next step in the pipeline is to create indexes on the embeddings and the metadata generated in the previous steps. This stage involves organizing high-dimensional vector embeddings into efficient data structures that enable fast and accurate similarity searches.

When you deploy AI Search endpoints and indexes, AI Search ensures fast and efficient lookups for your queries. You don't need to worry about testing and choosing the best indexing techniques.

For production RAG pipelines, Databricks recommends AI Search. Chunks and metadata are stored in a Delta table that backs an AI Search index, which uses Databricks-managed embeddings and serves low-latency similarity queries. Storing metadata alongside embeddings in the same Delta table enables efficient filtering during retrieval.
