---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_rag_chain/02_Retrieval"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Improve RAG chain quality - Retrieval

[← Query understanding](<01_Query_understanding.md>) · [Prompt augmentation →](<03_Prompt_augmentation.md>) · section 2/5 of [Improve RAG chain quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - The article describes the data pipeline and the steps for processing data for retrieval augmented generation (RAG).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-rag-chain); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The retrieval component of the RAG chain is responsible for finding the most relevant chunks of information given a retrieval query. In the context of unstructured data, retrieval typically involves one or a combination of semantic search, keyword-based search, and metadata filtering. The choice of retrieval strategy depends on the specific requirements of your application, the nature of the data, and the types of queries you expect to handle. Let's compare these options:

1. **Semantic search:** Semantic search uses an embedding model to convert each chunk of text into a vector representation that captures its semantic meaning. By comparing the vector representation of the retrieval query with the vector representations of the chunks, semantic search can retrieve conceptually similar documents, even if they don't contain the exact keywords from the query.
2. **Keyword-based search:** Keyword-based search determines the relevance of documents by analyzing the frequency and distribution of shared words between the retrieval query and the indexed documents. The more often the same words appear in both the query and a document, the higher the relevance score assigned to that document.
3. **Hybrid search:** Hybrid search combines the strengths of both semantic and keyword-based search by employing a two-step retrieval process. First, it performs a semantic search to retrieve a set of conceptually relevant documents. Then, it applies keyword-based search on this reduced set to further refine the results based on exact keyword matches. Finally, it combines the scores from both steps to rank the documents.

### Compare retrieval strategies

The following table contrasts each of these retrieval strategies against one another:

|  | Semantic search | Keyword search | Hybrid search |
| --- | --- | --- | --- |
| **Simple explanation** | If the same **concepts** appear in the query and a potential document, they are relevant. | If the same **words** appear in the query and a potential document, they are relevant. The **more words** from the query in the document, the more relevant that document is. | Runs BOTH a semantic search and keyword search, then combines the results. |
| **Example use case** | Customer support where user queries are different than the words in the product manuals. Example: “how do i turn my phone on?” and the manual section is called “toggling the power”. | Customer support where queries contain specific, non descriptive technical terms. Example: “what does model HD7-8D do?” | Customer support queries that combined both semantic and technical terms. Example: “how do I turn on my HD7-8D?” |
| **Technical approaches** | Uses embeddings to represent text in a continuous vector space, enabling semantic search. | Relies on discrete token-based methods like [bag-of-words](https://en.wikipedia.org/wiki/Bag-of-words_model), [TF-IDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf), [BM25](https://en.wikipedia.org/wiki/Okapi_BM25) for keyword matching. | Use a re-ranking approach to combine the results, such as reciprocal rank fusion or a re-ranking model. |
| **Strengths** | Retrieving contextually similar information to a query, even if the exact words are not used. | Scenarios requiring precise keyword matches, ideal for specific term-focused queries such as product names. | Combines the best of both approaches. |

### Ways to enhance the retrieval process

In addition to these core retrieval strategies, there are several techniques you can apply to further enhance the retrieval process:

- **Query expansion:** Query expansion can help capture a broader range of relevant documents by using multiple variations of the retrieval query. This can be achieved by either conducting individual searches for each expanded query, or using a concatenation of all expanded search queries in a single retrieval query.

Note

Query expansion must be done in conjunction with changes to the query understanding component (RAG chain). The multiple variations of a retrieval query are typically generated in this step.

- **Re-ranking:** After retrieving an initial set of chunks, apply additional ranking criteria (for example, sort by time) or a reranker model to re-order the results. Re-ranking can help prioritize the most relevant chunks given a specific retrieval query. Reranking with cross-encoder models such as [mxbai-rerank](https://huggingface.co/mixedbread-ai/mxbai-rerank-large-v1) and [ColBERTv2](https://developers.llamaindex.ai/python/examples/node_postprocessor/colbertrerank/) can yield an uplift in retrieval performance.
- **Metadata filtering:** Use metadata filters extracted from the query understanding step to narrow down the search space based on specific criteria. Metadata filters can include attributes like document type, creation date, author, or domain-specific tags. By combining metadata filters with semantic or keyword-based search, you can create more targeted and efficient retrieval.

Note

Metadata filtering must be done in conjunction with changes to the query understanding (RAG chain) and metadata extraction (data pipeline) components.
