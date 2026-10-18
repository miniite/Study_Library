---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_data_pipeline_rag/04_Chunking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build an unstructured data pipeline for RAG - Chunking

[← Data preprocessing](<03_Data_preprocessing.md>) · [Embedding →](<05_Embedding.md>) · section 4/5 of [Build an unstructured data pipeline for RAG](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to build an unstructured data pipeline for AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Diagram of document data being chunked for the vector index.](<../../_media/data_chunking_diagram_f6a031_ca68c0.png>)

After parsing the raw data into a more structured format, removing duplicates, and filtering out unwanted information, the next step is to break it down into smaller, manageable units called chunks. Segmenting large documents into smaller, semantically concentrated chunks ensures that retrieved data fits in the LLM's context while minimizing the inclusion of distracting or irrelevant information. The choices made on chunking will directly affect the retrieved data the LLM provides, making it one of the first layers of optimization in an RAG application.

When chunking your data, consider the following factors:

- **Chunking strategy:** The method you use to divide the original text into chunks. This can involve basic techniques such as splitting by sentences, paragraphs, specific character/token counts, and more advanced document-specific splitting strategies.
- **Chunk size:** Smaller chunks may focus on specific details but lose some surrounding contextual information. Larger chunks may capture more context but can include irrelevant information or be computationally expensive.
- **Overlap between chunks:** To ensure that important information is not lost when splitting the data into chunks, consider including some overlap between adjacent chunks. Overlapping can ensure continuity and context preservation across chunks and improve the retrieval results.
- **Semantic coherence:** When possible, aim to create semantically coherent chunks that contain related information but can stand independently as a meaningful unit of text. This can be achieved by considering the structure of the original data, such as paragraphs, sections, or topic boundaries.
- **Metadata:** [Relevant metadata](#metadata-extraction), such as the source document name, section heading, or product names, can improve retrieval. This additional information can help match retrieval queries to chunks.

### Data chunking strategies

Finding the proper chunking method is both iterative and context-dependent. There is no one-size-fits-all approach. The optimal chunk size and method depends on the specific use case and the nature of the data being processed. Broadly, chunking strategies can be viewed as the following:

- **Fixed-size chunking:** Split the text into chunks of a predetermined size, such as a fixed number of characters or tokens (for example, [LangChain CharacterTextSplitter](https://python.langchain.com/v0.2/docs/how_to/character_text_splitter/)). While splitting by an arbitrary number of characters/tokens is quick and easy to set up, it will typically not result in consistent semantically coherent chunks. This approach rarely works for production-grade applications.
- **Paragraph-based chunking:** Use the natural paragraph boundaries in the text to define chunks. This method can help preserve the chunks' semantic coherence, as paragraphs often contain related information (for example, [LangChain RecursiveCharacterTextSplitter](https://python.langchain.com/v0.2/docs/how_to/recursive_text_splitter/)).
- **Format-specific chunking:** Formats such as Markdown or HTML have an inherent structure that can define chunk boundaries (for example, markdown headers). Tools like LangChain's [MarkdownHeaderTextSplitter](https://python.langchain.com/v0.2/docs/how_to/markdown_header_metadata_splitter/#how-to-return-markdown-lines-as-separate-documents) or HTML [header](https://python.langchain.com/v0.2/docs/how_to/HTML_header_metadata_splitter/)/[section](https://python.langchain.com/v0.2/docs/how_to/HTML_section_aware_splitter/)-based splitters can be used for this purpose.
- **Semantic chunking:** Techniques such as topic modeling can be applied to identify semantically coherent sections in the text. These approaches analyze the content or structure of each document to determine the most appropriate chunk boundaries based on topic shifts. Although more involved than basic approaches, semantic chunking can help create chunks that are more aligned with the natural semantic divisions in the text (see [LangChain SemanticChunker](https://python.langchain.com/v0.2/docs/how_to/semantic-chunker/), for example).

### Example: Fix-sized chunking

![Image showing an example of fix-sized chunking of a document.](<../../_media/fix_sized_chunking_diagram_047fdb_ee8922.png>)

Fixed-size chunking example using LangChain's [RecursiveCharacterTextSplitter](https://python.langchain.com/docs/how_to/recursive_text_splitter/) with chunk\_size=100 and chunk\_overlap=20. [ChunkViz](https://chunkviz.up.railway.app/) provides an interactive way to visualize how different chunk sizes and chunk overlap values with Langchain's character splitters affect resulting chunks.
