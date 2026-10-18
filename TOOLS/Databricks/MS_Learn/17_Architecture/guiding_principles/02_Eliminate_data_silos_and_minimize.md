---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/guiding_principles/02_Eliminate_data_silos_and_minimize"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guiding principles - Eliminate data silos and minimize data movement

[← Curate data and offer trusted data-as-products](<01_Curate_data_and_offer_trusted_data.md>) · [Democratize value creation through self-service →](<03_Democratize_value_creation_through.md>) · section 2/6 of [Guiding principles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Guiding principles for a Databricks well-architected platform: curate trusted data products, eliminate silos, democratize AI, and build an open lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/guiding-principles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Don't create copies of a dataset with business processes relying on these different copies. Copies may become data silos that get out of sync, leading to lower quality of your data lake, and finally to outdated or incorrect insights. Also, for sharing data with external partners, use an enterprise sharing mechanism that allows direct access to the data in a secure way.

![Eliminate data silos and minimize data movement.](<../../_media/gp_no_data_silos_aacb0d_d9d2dc.png>)

To make the distinction clear between a data copy versus a data silo: A standalone or throwaway copy of data is not harmful on its own. It is sometimes necessary for boosting agility, experimentation, and innovation. However, if these copies become operational with downstream business data products dependent on them, they become data silos.

To prevent data silos, data teams usually attempt to build a mechanism or data pipeline to keep all copies in sync with the original. Since this is unlikely to happen consistently, data quality eventually degrades. This can also lead to higher costs and a significant loss of user trust. On the other hand, several business use cases require data sharing with partners or suppliers.

An important aspect is to securely and reliably share the latest version of the dataset. Copies of the dataset are often not sufficient, because they can get out of sync quickly. Instead, data should be shared via enterprise data-sharing tools.
