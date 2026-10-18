---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/datasources/03_Manage_existing_datasources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage datasources - Manage existing datasources

[← Parsers](<02_Parsers.md>) · [Edit datasource settings →](<04_Edit_datasource_settings.md>) · section 3/4 of [Create and manage datasources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - A datasource is a configured pipeline that ingests raw security data and applies parsers to write schematized, governed tables. Create, configure, and manage datasources in the Lakewatch UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/datasources/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage a datasource, open it from **Datasources**. The details page has three tabs:

- **Overview**: The datasource's description, recent runs, connection, ingestion stats, attached parsers, and its editable settings (processing schedule, run-as identity, compute, and annotations). Edit a setting by selecting it, adjusting the values, and clicking **Done**; add or change parsers from the **Parsers** section.
- **System errors**: The [system errors](<../system_errors.md>) raised for this datasource, each listed with its title, state, severity, assignee, event count, and creation time. Search by title, description, or comments, and filter by state. Select an error's title to open its details page.
- **Permissions**: The Unity Catalog privileges granted on the datasource. Use **Grant** and **Revoke** to manage access.

From the overflow menu (**⋮**) you can edit the datasource as YAML and delete the datasource. Deleting is the only way to stop a running datasource; it permanently removes the datasource, but the tables it already wrote aren't deleted.
