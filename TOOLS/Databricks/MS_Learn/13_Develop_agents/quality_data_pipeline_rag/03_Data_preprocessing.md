---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/quality_data_pipeline_rag/03_Data_preprocessing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build an unstructured data pipeline for RAG - Data preprocessing

[← Corpus composition and ingestion](<02_Corpus_composition_and_ingestion.md>) · [Chunking →](<04_Chunking.md>) · section 3/5 of [Build an unstructured data pipeline for RAG](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to build an unstructured data pipeline for AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag](https://learn.microsoft.com/en-us/azure/databricks/agents/tutorials/ai-cookbook/quality-data-pipeline-rag); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the data has been ingested, it is essential to clean and format the raw data into a consistent format suitable for embedding and retrieval.

### Parsing

After identifying the appropriate data sources for your retriever application, the next step is extracting the required information from the raw data. This process, known as parsing, involves transforming the unstructured data into a format that the RAG application can effectively use.

The specific parsing techniques and tools you use depend on the type of data you are working with. For example:

- **Text documents (PDFs, Word docs):** Off-the-shelf libraries like [unstructured](https://github.com/Unstructured-IO/unstructured) and [PyPDF2](https://pypdf2.readthedocs.io/en/3.x/) can handle various file formats and provide options for customizing the parsing process.
- **HTML documents:** HTML parsing libraries like [BeautifulSoup](https://beautiful-soup-4.readthedocs.io/en/latest/) and [lxml](https://pypi.org/project/lxml/) can be used to extract relevant content from web pages. These libraries can help navigate the HTML structure, select specific elements, and extract the desired text or attributes.
- **Images and scanned documents:** Optical Character Recognition (OCR) techniques are typically required to extract text from images. Popular OCR libraries include open source libraries such as [Tesseract](https://github.com/tesseract-ocr/tesseract) or SaaS versions like [Amazon Textract](https://aws.amazon.com/textract/ocr/), [Azure AI Vision OCR](https://azure.microsoft.com/products/ai-services/ai-vision/), and [Google Cloud Vision API](https://cloud.google.com/vision).

#### Best practices for parsing data

Parsing ensures data is clean, structured, and ready for embedding generation and AI Search. When parsing your data, consider the following best practices:

- **Data cleaning:** Preprocess the extracted text to remove irrelevant or noisy information, such as headers, footers, or special characters. Reduce the amount of unnecessary or malformed information your RAG chain needs to process.
- **Handling errors and exceptions:** Implement error handling and logging mechanisms to identify and resolve any issues encountered during the parsing process. This helps you to identify and fix problems quickly. Doing so often points to upstream issues with the quality of the source data.
- **Customizing parsing logic:** Depending on the structure and format of your data, you may need to customize the parsing logic to extract the most relevant information. While it may require additional effort upfront, invest the time to do this if necessary, as it often prevents many downstream quality issues.
- **Evaluating parsing quality:** Regularly assess the quality of the parsed data by manually reviewing a sample of the output. This can help you identify any issues or areas for improvement in the parsing process.

### Enrichment

Enrich data with additional metadata and remove noise. Although enrichment is optional, it can drastically improve your application's overall performance.

#### Metadata extraction

Generating and extracting metadata that captures essential information about the document's content, context, and structure can significantly improve a RAG application's retrieval quality and performance. Metadata provides additional signals that improve relevance, enable advanced filtering, and support domain-specific search requirements.

While libraries such as LangChain and LlamaIndex provide built-in parsers capable of automatically extracting associated standard metadata, it is often helpful to supplement this with custom metadata tailored to your specific use case. This approach ensures that critical domain-specific information is captured, improving downstream retrieval and generation. You can also use large language models (LLMs) to automate metadata enhancement.

Types of metadata include:

- **Document-level metadata:** File name, URLs, author information, creation and modification timestamps, GPS coordinates, and document versioning.
- **Content-based metadata:** Extracted keywords, summaries, topics, named entities, and domain-specific tags (product names and categories like PII or HIPAA).
- **Structural metadata:** Section headers, table of contents, page numbers, and semantic content boundaries (chapters or subsections).
- **Contextual metadata:** Source system, ingestion date, data sensitivity level, original language, or transnational instructions.

Storing metadata alongside chunked documents or their corresponding embeddings is essential for optimal performance. It will also help narrow down the retrieved information and improve the accuracy and scalability of your application. Additionally, integrating metadata into hybrid search pipelines, which means combining vector similarity search with keyword-based filtering, can enhance relevance, especially in large datasets or specific search criteria scenarios.

#### Deduplication

Depending on your sources, you can end up with duplicate documents or near duplicates. For instance, if you pull from one or more shared drives, multiple copies of the same document could exist in multiple locations. Some of those copies may have subtle modifications. Similarly, your knowledge base may have copies of your product documentation or draft copies of blog posts. If these duplicates remain in your corpus, you can end up with highly redundant chunks in your final index that can decrease the performance of your application.

You can eliminate some duplicates using metadata alone. For instance, if an item has the same title and creation date but multiple entries from different sources or locations, you can filter those based on the metadata.

However, this may not be enough. To help identify and eliminate duplicates based on the content of the documents, you can use a technique known as locality-sensitive hashing. Specifically, a technique called [MinHash](https://en.wikipedia.org/wiki/MinHash) works well here, and a Spark implementation is already available in [Spark ML](https://spark.apache.org/docs/latest/ml-guide.html#machine-learning-library-mllib-guide). It works by creating a hash for the document based on the words it contains and can then efficiently identify duplicates or near duplicates by joining on those hashes. At a very high level, this is a four-step process:

1. Create a feature vector for each document. If needed, consider applying techniques like stop word removal, stemming, and lemmatization to improve the results, and then tokenize into n-grams.
2. Fit a MinHash model and hash the vectors using [MinHash for Jaccard distance](https://spark.apache.org/docs/latest/ml-features.html#minhash-for-jaccard-distance).
3. Run a similarity join using those hashes to produce a result set for each duplicate or a near duplicate document.
4. Filter out the duplicates you don't want to keep.

A baseline deduplication step can select the documents to keep arbitrarily (such as the first one in the results of each duplicate or a random choice among the duplicates). A potential improvement would be to select the “best” version of the duplicate using other logic (such as most recently updated, publication status, or most authoritative source). Also, note that you may need to experiment with the featurization step and the number of hash tables used in the MinHash model to improve the matching results.

For more information, see Spark documentation for [locality-sensitive hashing](https://spark.apache.org/docs/latest/ml-features#minhash-for-jaccard-distance).

#### Filtering

Some of the documents you ingest into your corpus may not be useful for your agent, either because they are irrelevant to its purpose, too old or unreliable, or because they contain problematic content such as harmful language. Still, other documents may contain sensitive information you do not want to expose through your agent.

Therefore, consider including a step in your pipeline to filter out these documents by using any metadata, such as applying a toxicity classifier to the document to produce a prediction you can use as a filter. Another example would be applying a personally identifiable information (PII) detection algorithm to the documents to filter documents.

Finally, any document sources you feed into your agent are potential attack vectors for bad actors to launch data poisoning attacks. You can also consider adding detection and filtering mechanisms to help identify and eliminate those.
