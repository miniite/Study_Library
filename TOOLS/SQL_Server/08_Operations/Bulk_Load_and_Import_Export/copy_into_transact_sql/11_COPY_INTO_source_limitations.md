---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/11_COPY_INTO_source_limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - COPY INTO source limitations

[← Remarks](<10_Remarks.md>) · [Examples →](<12_Examples.md>) · section 11/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- When OneLake is the source, on Fabric Workspace Identity or Microsoft Entra ID are supported. SAS tokens, shared keys, and connection strings aren't supported.

- When OneLake is the source, Warehouse items aren't supported as source locations. Files must come from other Fabric items that expose files through OneLake storage.

- When OneLake is the source, paths must use workspace and item IDs. Friendly workspace and item names aren't supported.

- When OneLake is the source and `COPY INTO` uses the executing user's Microsoft Entra identity, Contributor permissions are required on both workspaces. The executing user must have at least the Contributor role on
  the source workspace and the target Warehouse workspace.
  
- When OneLake is the source and `COPY INTO` uses Fabric Workspace Identity, separate permissions apply. The workspace identity must have at least the Contributor role on the source workspace. The executing user doesn't need direct access to the source workspace, but must have at least the Viewer role on the target workspace and `INSERT` permission on the target table.

- When Azure Blob Storage or ADLS Gen2 is the source, `COPY INTO` supports only public storage accounts and storage accounts protected by a firewall. Private storage accounts (storage accounts with public network access
  disabled) aren't supported, even when Fabric private links are enabled.
