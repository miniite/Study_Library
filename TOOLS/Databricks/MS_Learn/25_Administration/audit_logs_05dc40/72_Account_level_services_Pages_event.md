---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/72_Account_level_services_Pages_event"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Pages events

[← Account-level services - Managed disaster recovery events](<71_Account_level_services_Managed_dis.md>) · [Account-level services - Unity Catalog events →](<73_Account_level_services_Unity_Catal.md>) · section 72/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 72/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level and are related to [Pages](<../../27_Unity_Catalog/pages/_index.md>).

Important

Pages is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Pages](<../../27_Unity_Catalog/pages/_index.md>).

These events are logged under the `service_name` of `pages`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createPage` | User creates a page. | - `domain_id` - `name` - `lifecycle_state` |
| `updatePage` | User updates a page's content or metadata. | - `page_id` - `name` - `lifecycle_state` |
| `deletePage` | User deletes a page. | - `page_id` |
| `getPage` | User views a page. | - `page_id` |
| `listPages` | User lists pages. | - `domain_id` - `lifecycle_state` |
| `createPageAssetLink` | User links an asset to a page. | - `page_id` - `category_kind` - `asset_type` - `asset_scope_id` - `asset_id` |
| `getPageAssetLink` | User views an asset link on a page. | - `page_id` - `link_id` - `category_kind` |
| `listPageAssetLinks` | User lists the asset links on a page. | - `page_id` - `category_kind` - `page_size` |
| `deletePageAssetLink` | User removes an asset link from a page. | - `page_id` - `link_id` - `category_kind` |
