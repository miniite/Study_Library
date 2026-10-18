---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/01_What_are_domains_What_are_subdomai"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - What are domains? + What are subdomains?

[← overview](<_index.md>) · [Curator permissions →](<02_Curator_permissions.md>) · section 1/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What are domains?

Domains are an organization layer that groups data products and assets by governed tags. Domains help users find data that relates to their needs more easily. To add an asset to a domain, add the corresponding governed tag to the asset. Large domains can be further divided into *subdomains* to partition assets by more specific business areas.

Domains and subdomains also organize [Pages](<../pages/_index.md>) by business area. Each domain has its own set of Pages, and a Page belongs to exactly one domain or subdomain.

![Browse by domain on the Discover page](<../../_media/browse_by_domain_039d3c_1e638c.png>)

A subdomain is a second level of hierarchy within a domain. Subdomains let you partition a large domain (for example, *Finance*) into more specific business areas (for example, *Audit*, *Tax*, or *FP&A*) without creating additional top-level domains.

The following rules apply when working with subdomains:

- **One level of nesting.** A domain can contain many subdomains, but subdomains cannot contain their own subdomains.
- **One parent per subdomain.** Each subdomain belongs to exactly one parent domain.
- **Many-to-many for assets.** An asset can belong to multiple domains and subdomains.
- **Subdomain assets appear in the parent domain.** Subdomains filter assets within their parent domain — they do not hide assets from it.
- **Built on governed tags with a shared prefix.** Subdomains use a `{parentDomainTag}/{subdomainName}` naming convention (for example, `Finance/Tax`). The parent domain tag is a separate tag from the subdomain tag: tagging an asset with `Finance/Tax` does not automatically tag it with `Finance`.

## Requirements

Note

Domains are an account-level concept that utilize governed tags. Domains that you configure apply to the whole account, not select workspaces.

On workspaces with the [compliance security profile (CSP)](<../../26_Security_compliance/enhanced_security_compliance/_index.md>) enabled, **Discover Page** is disabled by default. To use domains on these workspaces, a workspace admin must enable **Discover Page**. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
