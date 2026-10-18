---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_vision_models/02_Input_image_requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query vision models - Input image requirements

[← Requirements + Query examples](<01_Requirements_Query_examples.md>) · [Limitations of image understanding →](<03_Limitations_of_image_understanding.md>) · section 2/3 of [Query vision models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to write query requests for foundation models optimized for vision tasks served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-vision-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Model(s) | Supported formats | Multiple images per request | Image size limitations | Image resizing recommendations | Image quality considerations |
| --- | --- | --- | --- | --- | --- |
| `databricks-gpt-5` | - `JPEG` - `PNG` - `WebP` - `GIF` (Non-animated `GIF`) | Up to 500 individual image inputs per request | File size limit: Up to 10 MB total payload size per request | N/A | - No watermarks or logos - Clear enough for a human to understand |
| `databricks-gpt-5-mini` | - `JPEG` - `PNG` - `WebP` - `GIF` (Non-animated `GIF`) | Up to 500 individual image inputs per request | File size limit: Up to 10 MB total payload size per request | N/A | - No watermarks or logos - Clear enough for a human to understand |
| `databricks-gpt-5-nano` | - `JPEG` - `PNG` - `WebP` - `GIF` (Non-animated `GIF`) | Up to 500 individual image inputs per request | File size limit: Up to 10 MB total payload size per request | N/A | - No watermarks or logos - Clear enough for a human to understand |
| `databricks-gemma-3-12b` | - `JPEG` - `PNG` - `WebP` - `GIF` | *Up to 5 images* for API requests   - All provided images are processed in a request. | File size limit: 10 MB total across all images per API request | N/A | N/A |
| `databricks-llama-4-maverick` | - `JPEG` - `PNG` - `WebP` - `GIF` | *Up to 5 images* for API requests   - All provided images are processed in a request. | File size limit: 10 MB total across all images per API request | N/A | N/A |
| - `databricks-claude-fable-5-1` - `databricks-claude-sonnet-5` - `databricks-claude-sonnet-4-6` - `databricks-claude-sonnet-4-5` - `databricks-claude-haiku-5-5` - `databricks-claude-haiku-4-5` - `databricks-claude-opus-5-5` - `databricks-claude-opus-5` - `databricks-claude-opus-4-8` - `databricks-claude-opus-4-7` - `databricks-claude-opus-4-6` - `databricks-claude-opus-4-5` - `databricks-claude-opus-4-1` | - `JPEG` - `PNG` - `GIF` - `WebP` | - *Up to 20 images* for Claude.ai - *Up to 100 images* for API requests - All provided images are processed in a request, which is useful for comparing or contrasting them. | - Images larger than *8000x8000 px* are rejected. - If more than 20 images are submitted in one API request, the *maximum allowed size per image* is *2000 x 2000 px*. | For optimal performance, resize images before uploading if they are too large.   - If an image's *long edge exceeds 1568 pixels* or its *size exceeds ~1,600 tokens*, it is *automatically scaled down* while preserving aspect ratio. - *Very small images* (under *200 pixels on any edge*) may *degrade performance*. - To reduce latency, keep images within *1.15 megapixels* and at most *1568* pixels in both dimensions. | - Clarity: Avoid blurry or pixelated images. - Text in images:   - Ensure text is *legible* and not too smal.   - Avoid cropping out key visual context just to enlarge the text. |
| `databricks-deepseek-v4-1-flash` | - `JPEG` - `PNG` - `WebP` - `GIF` (first frame only) | Up to 30 images per API request | Up to 67,108,864 pixels per image (width × height). Requests are also subject to the [request payload limit](<../limits/05_Resource_and_payload_limits_for_Fo.md#resource-and-payload-limits-for-foundation-models-and-external-models>). | Resize images that exceed the pixel limit before sending the request. | N/A |

## Image to token conversion

This section applies only to Foundation Model APIs. For external models, refer to the provider's documentation.

Each image in a request to a foundation model adds to your token usage. See the [pricing calculator](https://www.databricks.com/product/pricing/genai-pricing-calculator) to estimate image pricing based on the token usage and model you are using.
