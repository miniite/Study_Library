---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_vision_models/03_Limitations_of_image_understanding"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query vision models - Limitations of image understanding

[← Input image requirements](<02_Input_image_requirements.md>) · [overview ↑](<_index.md>) · section 3/3 of [Query vision models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to write query requests for foundation models optimized for vision tasks served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section applies only to Foundation Model APIs. For external models, refer to the provider's documentation.

The following are image understanding limitations for the supported Databricks-hosted foundation models:

| Model | Limitations |
| --- | --- |
| The following Claude models are supported:   - `databricks-claude-fable-5-1` - `databricks-claude-sonnet-5` - `databricks-claude-sonnet-4-6` - `databricks-claude-sonnet-4-5` - `databricks-claude-opus-4-1` | The following are the limits for Claude models on Databricks:   - Avoid using Claude for tasks requiring perfect precision or sensitive analysis without human oversight. - **People identification**: Cannot identify or name people in images. - **Accuracy**: May misinterpret low-quality, rotated, or very small images (200 px). - **Spatial reasoning**: Struggles with precise layouts, such as reading analog clocks or chess positions. - **Counting**: Provides approximate counts, but may be inaccurate for many small objects. - **AI-generated images**: Cannot reliably detect synthetic or fake images. - **Inappropriate content**: Blocks explicit or policy-violating images. - **Healthcare**: Not suited for complex medical scans (for example, CTs and MRIs). It's not a diagnostic tool. |

## Additional resources

- [Query an embedding model](<../query_embedding_models.md>).
- [Query reasoning models](<../query_reason_models/_index.md>).
- [Query a chat model](<../query_chat_models/_index.md>).
