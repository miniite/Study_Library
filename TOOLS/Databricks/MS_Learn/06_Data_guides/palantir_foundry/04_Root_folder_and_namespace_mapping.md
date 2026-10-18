---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/palantir_foundry/04_Root_folder_and_namespace_mapping"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Palantir Foundry catalog federation - Root folder and namespace mapping

[← Step 2: Create a foreign catalog](<03_Step_2_Create_a_foreign_catalog.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Palantir Foundry catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Palantir Foundry catalog federation lets Unity Catalog govern Palantir Foundry Iceberg tables and query them directly from cloud storage on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry](https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a foreign catalog, you specify a Palantir Foundry folder (for example `/space-name/project-name/folder-name`) as the federation root. Unity Catalog maps its subfolders to foreign schemas and the Iceberg tables in those subfolders become foreign tables in Unity Catalog. This maps the deeper Foundry hierarchy onto a consistent three-level structure.

For example, if you federate the root folder `/sales/orders`:

```text
Palantir Foundry object                       Unity Catalog object
────────────────────────────────────────────  ──────────────────────────────────────────────────
sales                    (Foundry Space)
└── orders               (Foundry Project)    <foreign-catalog>                        (Catalog)
    └── shipments        (Foundry Folder)     <foreign-catalog>.shipments              (Schema)
        └── line_items   (Iceberg Table)      <foreign-catalog>.shipments.line_items   (Table)
```

The folder you federate becomes the catalog, each subfolder becomes a schema, and each Iceberg table becomes a foreign table.
