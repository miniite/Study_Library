---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/palantir_foundry/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Palantir Foundry catalog federation - Limitations

[← Root folder and namespace mapping](<04_Root_folder_and_namespace_mapping.md>) · [overview ↑](<_index.md>) · section 5/5 of [Palantir Foundry catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Palantir Foundry catalog federation lets Unity Catalog govern Palantir Foundry Iceberg tables and query them directly from cloud storage on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry](https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Palantir Foundry catalog federation has the following limitations:

- Palantir Foundry federation can access only Iceberg tables. Views are not supported.
- Private connectivity to the Palantir Foundry catalog is not supported.
- Schema and table names follow standard Unity Catalog naming limitations. Azure Databricks does not support names that contain a period (`.`), space (), or forward slash (`/`). See  [Securable object naming requirements](<../../27_Unity_Catalog/requirements.md#naming-requirements>).
- A [root folder](#root-folder) that is a single-level folder in Foundry (a folder that contains only tables and no subfolders to map to schemas) surfaces no schemas or tables. The federation requires at least one level of subfolders to map to Unity Catalog schemas.

See [Limitations](<../../21_Tables/iceberg/_index.md>) for Iceberg-related limitations.

## Troubleshooting

The following section describes common errors and their resolutions.

### `Failed to create request URI` or invalid root folder

- The `root_folder` option doesn't match a folder path in your Palantir Foundry instance. Verify the path.

### Authentication failed when creating the connection

The Palantir Foundry third-party application credentials are not valid, or the authenticating identity does not have access to the federated root folder. Confirm the client ID and secret (for OAuth M2M) or re-authenticate (for OAuth U2M), and verify that the identity has permission on the root folder. See [Requirements](#requirements).
