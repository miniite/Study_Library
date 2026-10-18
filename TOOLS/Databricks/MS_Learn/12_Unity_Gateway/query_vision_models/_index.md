---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_vision_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query vision models

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to write query requests for foundation models optimized for vision tasks served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to write query requests for foundation models optimized for vision tasks, and served by [Unity Gateway](<../../28_AI_governance/ai_gateway.md>).

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query the databricks-claude-sonnet-4-5 model using the OpenAI client, sending a base64-encoded image from a URL alongside a text question, and print the response.
```

Model Serving provides a unified API to understand and analyze images using a variety of foundation models, unlocking powerful multimodal capabilities. This functionality is available through select Databricks-hosted models as part of [Foundation Model APIs](<../foundation_model_apis.md>) and serving endpoints that serve [external models](<../external_models/_index.md>).

## Sections (read in order)

1. [Requirements + Query examples](<01_Requirements_Query_examples.md>)
2. [Input image requirements](<02_Input_image_requirements.md>)
3. [Limitations of image understanding](<03_Limitations_of_image_understanding.md>)
