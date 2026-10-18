---
id: "TOOLS/Databricks/MS_Learn/11_Genie/databricks_ai_trust/03_Code_execution_and_accuracy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI assistive features trust and safety - Code execution and accuracy

[← Storage and access](<02_Storage_and_access.md>) · [Data residency and compliance →](<04_Data_residency_and_compliance.md>) · section 3/5 of [Databricks AI assistive features trust and safety](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - How Databricks protects data you submit to AI assistive features such as Genie Code, Genie Agents, and Genie One.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/databricks-ai-trust); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Does Genie execute code?

Genie Agents are designed with read-only access to customer data, so they can only generate and run read-only SQL queries.

Like Genie Agents, Genie One chat has read-only access to your data, so it generates and runs only read-only SQL queries against data you have permission to access.

Genie Code can run code in the notebook and SQL editor. By default, Genie Code uses auto-approve, where an AI classifier approves the actions that carry out your request and is designed to block actions that go beyond it. You can change the approval mode so that Genie Code asks for your confirmation before it runs code. See [Approve tool actions](<../navigate_genie_code/_index.md>). If you want Genie Code to respond without running code, say so in your prompt.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Review and test AI-generated code before you run it.

### Has Databricks done any assessment to evaluate the accuracy and appropriateness of the responses from AI assistive features?

Yes, Databricks has done extensive testing of all of our AI assistive features based on their expected use cases and using simulated user inputs to increase the accuracy and appropriateness of responses. That said, AI is an emerging technology, and AI assistive features may provide inaccurate or inappropriate responses.
