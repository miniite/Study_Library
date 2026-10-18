---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/detect_sensitive_data/04_Detection_accuracy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detect sensitive data with a service policy - Detection accuracy

[← Supported categories](<03_Supported_categories.md>) · [Block other sensitive data with an LLM judge →](<05_Block_other_sensitive_data_with_an.md>) · section 4/5 of [Detect sensitive data with a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Detect sensitive data on AI model services and MCP services with the built-in Sensitive Data Detection service policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sensitive Data Detection is tuned differently for its two actions. Redaction should catch as much sensitive data as possible, since a missed value is worse than an over-redaction, so it is optimized for recall. A block denies the request outright, so it should fire only when confident, and is optimized for precision.

On public benchmarks, block precision is 0.99 across the 15 categories, so blocks rarely fire on non-sensitive content, and redaction recall is 0.96. Recall is at or near 1.0 for most categories; it is lower for a few types, such as US passport numbers, where the benchmark data carries heavy format variety rather than the detector missing well-formed values.

Detection is deterministic and fast. It adds well under 50 ms to a request, even on a large (100-turn) conversation.

These numbers come from public sources: the [AI4Privacy pii-masking-200k dataset](https://huggingface.co/datasets/ai4privacy/pii-masking-200k), the [Faker generator](https://faker.readthedocs.io/en/master/), and values built from each identifier's published check-digit and format specifications (for example, the Aadhaar Verhoeff and UK NHS mod-11 checks).
