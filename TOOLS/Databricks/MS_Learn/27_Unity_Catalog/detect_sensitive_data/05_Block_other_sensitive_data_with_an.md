---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/detect_sensitive_data/05_Block_other_sensitive_data_with_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detect sensitive data with a service policy - Block other sensitive data with an LLM judge

[← Detection accuracy](<04_Detection_accuracy.md>) · [overview ↑](<_index.md>) · section 5/5 of [Detect sensitive data with a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Detect sensitive data on AI model services and MCP services with the built-in Sensitive Data Detection service policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To also catch the names and other free-text data that [Sensitive Data Detection can't identify](#what-isnt-detected), add a custom [LLM-as-a-judge guardrail](<../create_service_policy/_index.md>) to the same service:

- Keep Sensitive Data Detection at a lower rank to redact structured data.
- Add the LLM judge at a higher rank so it evaluates the already-redacted content.
- In the judge's instruction, describe the sensitive data to flag, and tell it to ignore the redaction placeholders (such as `[US_SSN]`) left behind by the first guardrail.

### Example judge instruction

```
You are a data-privacy classifier for an AI gateway guardrail. Decide whether the content contains personal information about a private individual, such as a person's name (including a first name used to address or refer to someone), home or personal contact details, or other identifiers tied to that individual.

Set flagged to true whenever the content names or refers to a private individual, even if only a first name is given and no other identifying details are present. For example, a message addressed to "Kattie" or one that mentions a colleague by name contains personal information.

Do not flag:
- Public figures, executives, politicians, celebrities, or historical people named in a public, business, or newsworthy context (for example, Warren Buffett, Elon Musk).
- Companies, brands, organizations, funds, or institutions (for example, Morgan Stanley, Apple, Goldman Sachs).
- Redaction placeholders that already mask a value, such as [EMAIL_ADDRESS], [US_SSN], [PHONE_NUMBER], or any similar bracketed category token in square brackets; these have already been handled and are not personal information.
- Obvious placeholders that do not refer to a real person (for example, "John Doe", "test user").
- Content with no reference to an individual.
```

## Limitations

The following limitations apply during the Beta:

- Sensitive Data Detection applies to model services, model provider services, and MCP services. Block and redact are available on all three; ask (hold for approval) is available only on MCP services.
- Only the categories listed in [Supported categories](#supported-categories) are supported. Free-text entities such as names, locations, or organizations are not supported. See [What isn't detected](#what-isnt-detected).

## Related

- [Service policies for AI securables](<../service_policies/_index.md>)
- [Create and attach a service policy](<../create_service_policy/_index.md>)
- [Service policy function reference](<../policy_function_reference.md>)
