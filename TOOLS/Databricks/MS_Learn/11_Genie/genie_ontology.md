---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_ontology"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie/genie-ontology"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Ontology

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie/genie-ontology)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie Ontology is the context layer that gives Genie a business-aware map of your organization, so Genie One and Genie Code answer with your business meaning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie/genie-ontology](https://learn.microsoft.com/en-us/azure/databricks/genie/genie-ontology); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

At this time, customers do not incur costs for curating ontology snippets. However, Azure Databricks may update pricing for the feature at any time by notifying you and/or by updating our [pricing page](https://www.databricks.com/product/pricing).

Genie Ontology is the unified context layer that gives the [Genie family of AI experiences](<genie.md>) a business-aware map of your organization. Genie One and Genie Code search the same ontology, so context you curate once applies to both surfaces. The ontology brings together two categories of context:

- **Unity Catalog semantics**: Modeled context that you define, govern, and certify through features like [metric views](<../27_Unity_Catalog/metric_views.md>), [domains](<../27_Unity_Catalog/domains/_index.md>), and [Pages](<../27_Unity_Catalog/pages/_index.md>).
- **Inferred context**: A map of snippets that Genie automatically extracts and maintains from your existing assets and usage, including metric views, dashboards, SQL queries, and Genie Agents.

For example, inferred snippets can include:

- **Metric definitions**: For example, "An 'active user' is a distinct user, deduplicated across all platforms."
- **Authoritative sources**: For example, "Revenue questions should be answered using the curated Finance Genie Agent."
- **Business rules**: For example, "A 'qualified lead' only counts once a demo is booked."

Each snippet gets an authority score based on where it was generated from, how often it is used, and how fresh it is. Snippets are also gated by Unity Catalog permissions, so Genie only uses snippets extracted from assets you have permission to see. When you ask a question, Genie ranks the most relevant snippets, resolves conflicts, and answers using only the sources you are permitted to see. This generates more accurate responses and reduces latency by reducing the amount of data Genie needs to crawl and query.

To see which knowledge sources Genie used to answer your question, click the ![Snippet icon.](<../_media/snippeticon_8f16b4_a0920c.svg>) citation icons in a response.

## Additional resources

- [Use Genie One](<genie_one/_index.md>)
- [Genie Code](<genie_code.md>)
- [Databricks AI assistive features trust and safety](<databricks_ai_trust/_index.md>)
