---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/domains/07_Manage_domains_with_the_REST_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Domains and subdomains - Manage domains with the REST API

[← Customize the **Discover** page, domain, and subdomain layouts](<06_Customize_the_Discover_page_domain.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Domains and subdomains](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Create and manage domains and subdomains to organize data assets by business purpose in the Discover page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/domains); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Create, read, update, and delete domains with the UI or programmatically with the domains REST API. If your organization maintains many domains, use the API to manage domains as code and automate provisioning.

Managing domains with the API requires the `MANAGE DISCOVER` permission, the same permission required to manage domains in the UI. See [Curator permissions](#manage-discovery). Authenticate your requests with a Databricks personal access token for your workspace user or OAuth.

For the list of API operations with the full request and response details, see the [Domains REST API reference](https://docs.databricks.com/api/domains/v1/domain).

### Manage domains with Terraform

Manage domains as code with the `databricks_domain` resource in the Azure Databricks Terraform provider. For example:

```hcl
resource "databricks_domain" "finance" {
  tag_key     = "finance"
  subtitle    = "Financial data assets"
  description = "Curated finance datasets for the analytics org."

  icon = {
    name  = "BANK"
    color = "#1B5E20"
  }
}
```

The provider also includes data sources for reading existing domains.
