---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/legacy_visualizations/05_Images"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy visualizations - Images

[← `displayHTML` function](<04_displayHTML_function.md>) · [Visualizations in Python →](<06_Visualizations_in_Python.md>) · section 5/7 of [Legacy visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about legacy visualizations in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Columns containing image data types are rendered as rich HTML. Azure Databricks attempts to render image thumbnails for `DataFrame` columns matching the Spark [ImageSchema](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/ml/image/ImageSchema$.html).
Thumbnail rendering works for any images successfully read in through the `spark.read.format('image')` function. For image values generated through other means, Azure Databricks supports the rendering of 1, 3, or 4 channel images (where each channel consists of a single byte), with the following constraints:

- **One-channel images**: `mode` field must be equal to 0. `height`, `width`, and `nChannels`
  fields must accurately describe the binary image data in the `data` field.
- **Three-channel images**: `mode` field must be equal to 16. `height`, `width`, and `nChannels`
  fields must accurately describe the binary image data in the `data` field. The `data` field
  must contain pixel data in three-byte chunks, with the channel ordering `(blue, green, red)` for
  each pixel.
- **Four-channel images**: `mode` field must be equal to 24. `height`, `width`, and `nChannels`
  fields must accurately describe the binary image data in the `data` field. The `data` field
  must contain pixel data in four-byte chunks, with the channel ordering `(blue, green, red, alpha)`
  for each pixel.

### Example

Suppose you have a folder containing some images:

![Folder of image data](<../../_media/sample_image_data_d4bbfc_7272a3.png>)

If you read the images into a DataFrame and then display the DataFrame, Azure Databricks renders thumbnails of the images:

```python
image_df = spark.read.format("image").load(sample_img_dir)
display(image_df)
```

![Display image DataFrame](<../../_media/image_data_ecf076_2646ab.png>)
