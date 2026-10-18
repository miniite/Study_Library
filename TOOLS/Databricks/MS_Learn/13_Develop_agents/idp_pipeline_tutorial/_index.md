---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/idp_pipeline_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/idp-pipeline-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Document Intelligence powered by AI Functions

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/idp-pipeline-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Build an end-to-end intelligent document processing pipeline using AI Functions and a medallion architecture to ingest, parse, classify, and extract data from PDFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/idp-pipeline-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/idp-pipeline-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/generative-ai/intelligent-document-processing-pipeline.html)

This tutorial demonstrates an end-to-end **Intelligent Document Processing (IDP)** pipeline using three Databricks AI Functions.

```text
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  BRONZE                SILVER                                                           GOLD                                                        │
│                                                                                                                                                     │
│                                                                                         ┌── gold_consulting_agreements (scope, compensation, ...)   │
│                                                                                         ├── gold_marketing_agreements (territory, campaign, ...)    │
│  raw_contracts ──▶ parsed_contracts ──▶ classified_contracts ──▶ extracted fields ──▶   ├── gold_hosting_agreements (SLA, uptime, fees, ...)        │
│  (Auto Loader)    (ai_parse_document)   (ai_classify)           (ai_extract)            └── gold_affiliate_agreements (commission, terms, ...)      │
│                                                                                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The pipeline processes SEC-filed legal agreements, classifying each into one of five categories (affiliate, marketing, consulting, hosting, escrow) and extracting relevant terms like party names, dates, and compensation details.

**Prerequisites**

- Serverless compute or a SQL warehouse with AI Functions enabled
- Access to the sample data volume at `/Volumes/samples/sec/contracts/`

Note

The `samples.sec.contracts` data set is available in all workspaces by default. To process your own PDFs, change `SOURCE_PATH` in the next cell to a Unity Catalog volume that contains your files. For ingesting PDFs from external sources such as SharePoint or Google Drive, Databricks recommends [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/).

```python
from pyspark.sql import functions as F
import json
import uuid

# Source path — point this at a Unity Catalog volume containing your PDF files.
# The sample path below contains SEC-filed legal agreements.
SOURCE_PATH = "/Volumes/samples/sec/contracts/"

# Serverless compute does not support .cache(), so intermediate results are
# materialized to temp tables instead. A random suffix avoids collisions
# if multiple users run the tutorial concurrently.
_TMP_SUFFIX = uuid.uuid4().hex[:8]
```

## Sections (read in order)

1. [Configuration](<01_Configuration.md>)
2. [Silver Layer — Parse & Classify](<02_Silver_Layer_Parse_Classify.md>)
3. [(Optional) Persist to Delta Tables](<03_Optional_Persist_to_Delta_Tables.md>)
