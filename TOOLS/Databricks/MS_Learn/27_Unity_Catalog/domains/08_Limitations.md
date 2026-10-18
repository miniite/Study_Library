---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - Limitations

[← Manage domains with the REST API](<07_Manage_domains_with_the_REST_API.md>) · [overview ↑](<_index.md>) · section 8/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- For the limit on the total number of domains and subdomains you can create per account (combined), see [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
- For limitations on the number of tags you can apply, see [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
- Subdomains support only one level of nesting. A subdomain cannot contain its own subdomains.
- Subdomains must be created and managed from a workspace-level **Manage Discover** page. Account-level subdomain management is not available in this release.
- The REST API and Terraform provider don't support customizing **Discover** page or domain-page sections. To customize sections, use the UI. See [Customize the **Discover** page, domain, and subdomain layouts](#customizing-domain-discover-layout).
