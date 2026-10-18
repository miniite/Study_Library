---
id: "TOOLS/Databricks/MS_Learn/11_Genie/databricks_ai_trust/04_Data_residency_and_compliance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI assistive features trust and safety - Data residency and compliance

[← Code execution and accuracy](<03_Code_execution_and_accuracy.md>) · [Databricks-hosted models →](<05_Databricks_hosted_models.md>) · section 4/5 of [Databricks AI assistive features trust and safety](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - How Databricks protects data you submit to AI assistive features such as Genie Code, Genie Agents, and Genie One.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### How is my traffic routed through Geos?

Databricks AI assistive features are [designated services](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services) that use [Databricks Geos](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos) to manage data residency when processing customer content. Traffic routing depends on your region and whether [cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing) is enabled (the **Enforce data processing within workspace Geography for Designated Services** is disabled).

### Can I use AI assistive features with tables that process regulated data (PHI, PCI, IRAP, FedRAMP)?

Yes. To do so, you must comply with requirements, such as enabling the [compliance security profile](<../../26_Security_compliance/security_profile.md>), and add the relevant compliance standard as part of the compliance security profile configuration.
