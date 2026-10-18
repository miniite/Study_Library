---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/guiding_principles/03_Democratize_value_creation_through"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guiding principles - Democratize value creation through self-service

[← Eliminate data silos and minimize data movement](<02_Eliminate_data_silos_and_minimize.md>) · [Adopt an organization-wide data and AI governance strategy →](<04_Adopt_an_organization_wide_data_an.md>) · section 3/6 of [Guiding principles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Guiding principles for a Databricks well-architected platform: curate trusted data products, eliminate silos, democratize AI, and build an open lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The best data lake cannot provide sufficient value, if users cannot access the platform or data for their BI and ML/AI tasks easily. Lower the barriers to accessing data and platforms for all business units. Consider lean data management processes and provide self-service access for the platform and the underlying data.

![Democratize value creation through self-service.](<../../_media/gp_data_self_service_f7b487_baade6.png>)

Businesses that have successfully moved to a data-driven culture will thrive. This means every business unit derives its decisions from analytical models or from analyzing its own or centrally provided data. For consumers, data has to be easily discoverable and securely accessible.

A good concept for data producers is “data as a product”: The data is offered and maintained by one business unit or business partner like a product and consumed by other parties with proper permission control. Instead of relying on a central team and potentially slow request processes, these data products must be created, offered, discovered, and consumed in a self-service experience.

However, it's not just the data that matters. The democratization of data requires the right tools to enable everyone to produce or consume and understand the data. For this, you need a modern data and AI platform that provides the infrastructure and tooling for building data products without duplicating the effort of setting up another tool stack.
