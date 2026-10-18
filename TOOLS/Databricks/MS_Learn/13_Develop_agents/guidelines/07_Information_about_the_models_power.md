---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guidelines/07_Information_about_the_models_power"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a guidelines LLM judge - Information about the models powering LLM judges

[← Real world examples](<06_Real_world_examples.md>) · [overview ↑](<_index.md>) · section 7/7 of [Create a guidelines LLM judge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Guidelines judges in MLflow evaluate GenAI outputs against pass/fail natural-language criteria for compliance, tone, and accuracy, with no evaluation code required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- LLM judges might use third-party services to evaluate your AI applications, including Azure OpenAI operated by Microsoft.
- For Azure OpenAI, Databricks has opted out of Abuse Monitoring so no prompts or responses are stored with Azure OpenAI.
- When cross-Geo processing is disabled, LLM judges process content in the workspace's [Databricks Geo](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos). If no eligible in-Geo model is available, the judge returns a geo-restriction error. When [cross-Geo processing](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing) is enabled, LLM judges can process content in other Geos.
- Disabling [Partner-powered AI features](<../../11_Genie/partner_powered.md>) prevents the LLM judge from calling partner-powered models. You can still use LLM judges by providing your own model.
- LLM judges are intended to help customers evaluate their AI agents/applications, and LLM judge outputs should not be used to train, improve, or fine-tune an LLM.

## Additional resources

- [Use built-in LLM judges](<../scorers.md>) - Evaluate quality with MLflow's other research-backed, built-in LLM judges
- [Create custom LLM judges](<../custom_judge.md>) - Build custom judges for your specific needs
- [Align judges with human feedback](<../align_judges/_index.md>) - Improve judge accuracy to match your quality standards
