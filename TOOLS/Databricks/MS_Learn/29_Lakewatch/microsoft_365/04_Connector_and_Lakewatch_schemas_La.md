---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/microsoft_365/04_Connector_and_Lakewatch_schemas_La"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Microsoft 365 audit logs - Connector and Lakewatch schemas - Lakewatch-managed columns

[← Connector and Lakewatch schemas](<03_Connector_and_Lakewatch_schemas.md>) · [Connector and Lakewatch schemas - Raw connector table schemas →](<05_Connector_and_Lakewatch_schemas_Ra.md>) · section 4/7 of [Microsoft 365 audit logs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Lakewatch provides an API connector to ingest audit logs from Microsoft 365.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/microsoft-365); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The connector adds the following columns to each raw source row:

- `lw_id`: A non-null string that Lakewatch uses as the primary key. The connector derives a stable, time-sortable ID from the Microsoft `CreationTime` and `Id` fields. The ID supports deduplication across incremental syncs.
- `time`: A non-null UTC timestamp parsed from `CreationTime`. The connector uses `time` as the cursor field for incremental ingestion.

Parsed tables carry `lw_id` forward. The parser also assigns the parsed `time` column and adds:

- `lw_meta`: Standard Lakewatch processing metadata.
- `lw_observables`: Values extracted from fields marked as security observables in the parser.

For more information, see [Parser reference](<../parser_reference/_index.md>).
