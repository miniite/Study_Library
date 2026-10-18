---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/integrations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow Tracing Integrations

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/)

<!-- explainer:start -->
> **From Microsoft Learn** - Explore MLflow Tracing Integrations for popular GenAI libraries and frameworks
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow Tracing is integrated with a wide array of popular Generative AI libraries and frameworks, offering a **one-line automatic tracing** experience for all of them. This allows you to gain immediate observability into your agents with minimal setup.

This broad support means you can gain observability without significant code changes, leveraging the tools you already use. For custom components or unsupported libraries, MLflow also provides powerful [manual tracing APIs](<../manual_tracing/_index.md>).

Automatic tracing captures your application's logic and intermediate steps, such as LLM calls, tool usage, and agent interactions, based on your implementation of the specific library or SDK.

Note

On serverless compute clusters, autologging for genAI tracing frameworks is not automatically enabled. You must explicitly enable autologging by calling the appropriate `mlflow.<library>.autolog()` function for the specific integrations you want to trace.

Note

The quick-start examples on this page require MLflow 3.14 or later because they store traces in Unity Catalog.

## Sections (read in order)

1. [Top Integrations at a Glance](<01_Top_Integrations_at_a_Glance.md>)
2. [Browse all integrations](<02_Browse_all_integrations.md>)
3. [Secure API Key Management](<03_Secure_API_Key_Management.md>)
