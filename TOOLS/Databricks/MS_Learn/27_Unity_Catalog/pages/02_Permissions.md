---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/pages/02_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pages - Permissions

[← What's in a Page](<01_What_s_in_a_Page.md>) · [Create a Page →](<03_Create_a_Page.md>) · section 2/6 of [Pages](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Author and govern Pages that define business concepts in Unity Catalog, organized under domains for people and Genie to reference as authoritative context.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Page inherits access from the domain or subdomain it belongs to: anyone who can access the domain can read its published Pages. You don't grant permissions on a Page directly. What a user can do with a domain's Pages depends on their persona:

| Persona | Access |
| --- | --- |
| [Consumer](<../data_discovery.md#personas>) | Consumers can create and publish Pages. They can also view, comment on, and suggest edits to published Pages that they don't own. Consumer is the baseline persona for anyone with Discover access. By default, a consumer who creates a Page becomes its Page owner. |
| Page owner | A Page owner can edit their own draft and published Pages directly, accept or reject suggestions, delete comments on their Pages, change the Page owner, and unpublish their Pages. |
| [Curator](<../data_discovery.md#personas>) | Curators can do everything a Page owner can do, on any Page in the domains and subdomains where they hold curator permissions (`MANAGE DISCOVER` at the account level, or `MANAGE` on a domain or subdomain). Account admins can grant curator permissions at the account, domain, or subdomain level. See [Curator permissions](<../domains/_index.md>). |

Account admins and workspace admins automatically hold account-level `MANAGE DISCOVER` and act as curators over every domain and Page. Account admins can grant `MANAGE DISCOVER` to others at the account level, or `MANAGE` on a specific domain or subdomain. See [Curator permissions](<../domains/_index.md>).
