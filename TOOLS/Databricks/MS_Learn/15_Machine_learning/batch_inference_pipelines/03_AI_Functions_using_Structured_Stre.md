---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/batch_inference_pipelines/03_AI_Functions_using_Structured_Stre"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy batch inference pipelines - AI Functions using Structured Streaming

[← Automate batch inference jobs using Databricks workflows](<02_Automate_batch_inference_jobs_usin.md>) · [overview ↑](<_index.md>) · section 3/3 of [Deploy batch inference pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to deploy batch inference pipelines that use AI Functions. This article demonstrates examples for deploying pipelines as scheduled workflows and structured streaming using ai\_query and a Databricks hosted foundation model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/batch-inference-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apply AI inference in near real-time or micro-batch scenarios using `ai_query` and [Structured Streaming](<../../22_Apache_Spark/concepts.md>).

### Step 1. Read your static Delta table

Read your static Delta table as if it were a stream.

```python
from pyspark.sql import SparkSession
import pyspark.sql.functions as F

spark = SparkSession.builder.getOrCreate()

# Spark processes all existing rows exactly once in the first micro-batch.
df = spark.table("enterprise.docs")  # Replace with your table name containing enterprise documents
df.repartition(50).write.format("delta").mode("overwrite").saveAsTable("enterprise.docs")
df_stream = spark.readStream.format("delta").option("maxBytesPerTrigger", "50K").table("enterprise.docs")

# Define the prompt outside the SQL expression.
prompt = (
    "You are provided with an enterprise document. Summarize the key points in a concise paragraph. "
    "Do not include extra commentary or suggestions. Document: "
)
```

### Step 2. Apply `ai_query`

Spark processes this only once for static data unless new rows arrive in the table.

```python
df_transformed = df_stream.select(
    "document_text",
    F.expr(f"""
      ai_query(
        'system.ai.meta-llama-3-1-8b-instruct',
        CONCAT('{prompt}', document_text)
      )
    """).alias("summary")
)
```

### Step 3: Write the summarized output

Write the summarized output to another Delta table

```python
# Time-based triggers apply, but only the first trigger processes all existing static data.
query = df_transformed.writeStream \
    .format("delta") \
    .option("checkpointLocation", "/tmp/checkpoints/_docs_summary") \
    .outputMode("append") \
    .toTable("enterprise.docs_summary")

query.awaitTermination()
```
