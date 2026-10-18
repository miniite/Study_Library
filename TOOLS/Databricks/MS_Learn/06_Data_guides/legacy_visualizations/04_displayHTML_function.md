---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/legacy_visualizations/04_displayHTML_function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy visualizations - `displayHTML` function

[← Structured Streaming DataFrames](<03_Structured_Streaming_DataFrames.md>) · [Images →](<05_Images.md>) · section 4/7 of [Legacy visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about legacy visualizations in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks programming language notebooks (Python, R, and Scala) support HTML graphics using the `displayHTML` function;
you can pass the function any HTML, CSS, or JavaScript code. This function supports interactive graphics using JavaScript libraries such as D3.

For examples of using `displayHTML`, see:

- [HTML, D3, and SVG in notebooks](https://learn.microsoft.com/en-us/azure/databricks/visualizations/html-d3-and-svg)

- [Embed static images in notebooks](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/filestore#static-images)

Note

The `displayHTML` iframe is served from the domain `databricksusercontent.com`, and the iframe sandbox includes the `allow-same-origin` attribute. `databricksusercontent.com` must be accessible from your browser. If it is currently blocked by your corporate network, it must added to an allow list.
