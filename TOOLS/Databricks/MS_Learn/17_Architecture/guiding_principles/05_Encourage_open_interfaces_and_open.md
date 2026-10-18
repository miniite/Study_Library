---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/guiding_principles/05_Encourage_open_interfaces_and_open"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guiding principles - Encourage open interfaces and open formats

[← Adopt an organization-wide data and AI governance strategy](<04_Adopt_an_organization_wide_data_an.md>) · [Build to scale and optimize for performance and cost →](<06_Build_to_scale_and_optimize_for_pe.md>) · section 5/6 of [Guiding principles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Guiding principles for a Databricks well-architected platform: curate trusted data products, eliminate silos, democratize AI, and build an open lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Open interfaces and data formats are crucial for interoperability between the lakehouse and other tools. It simplifies integration with existing systems and also opens up an ecosystem of partners who have integrated their tools with the platform.

![Encourage open interfaces and open data formats.](<../../_media/gp_open_interfaces_formats_d61f4a_273af7.png>)

Open interfaces are critical to enabling interoperability and preventing dependency on any single vendor. Traditionally, vendors built proprietary technologies and closed interfaces that limited enterprises in the way they can store, process and share data.

Building upon open interfaces helps you build for the future:

- It increases the longevity and portability of the data so that you can use it with more applications and for more use cases.
- It opens an ecosystem of partners who can quickly leverage the open interfaces to integrate their tools into the Databricks platform.

Finally, by standardizing on open formats for data, total costs will be significantly lower; one can access the data directly on the cloud storage without the need to pipe it through a proprietary platform that can incur high egress and computation costs.
