---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/cloud_storage/02_Prepare_your_data_for_ingestion"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cloud storage - Prepare your data for ingestion

[← Prerequisites](<01_Prerequisites.md>) · [Create the datasource →](<03_Create_the_datasource.md>) · section 2/4 of [Cloud storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Ingest files from Amazon S3, Azure Data Lake Storage, or Google Cloud Storage into a Lakewatch datasource using Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each Lakewatch datasource ingests from a single directory and reads all files using **one file format**. Before creating a datasource, organize your cloud storage so that each directory you plan to ingest contains:

- **One file format**: All files must be the same format (for example, all JSON, all Parquet, or all CSV). Files in different formats cause parse errors.
- **One source type**: Files should come from the same source system and share a compatible schema (for example, all AWS CloudTrail logs, or all CrowdStrike detection events). Minor schema variations within the same format are handled automatically, but mixing fundamentally different schemas in one directory isn't supported.

**Example directory structure:**

```text
s3://my-security-bucket/
├── cloudtrail/           ← Datasource 1 (JSON)
│   ├── 2025/01/01/
│   │   ├── event1.json.gz
│   │   └── event2.json.gz
│   └── 2025/01/02/
│       └── event3.json.gz
├── vpc-flow-logs/        ← Datasource 2 (Parquet)
│   ├── region=us-east-1/
│   │   └── flowlogs.parquet
│   └── region=us-west-2/
│       └── flowlogs.parquet
└── waf-logs/             ← Datasource 3 (JSON)
    └── waf-events.json
```

Each top-level directory becomes a separate Lakewatch datasource. Subdirectories are traversed automatically, including Hive-style partitioned paths (like `region=us-east-1/`), which Lakewatch detects and maps as partition columns.
