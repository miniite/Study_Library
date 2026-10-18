---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/legacy_visualizations/06_Visualizations_in_Python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy visualizations - Visualizations in Python

[← Images](<05_Images.md>) · [Visualizations in R →](<07_Visualizations_in_R.md>) · section 6/7 of [Legacy visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about legacy visualizations in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### In this section:

- [Seaborn](#seaborn)
- [Other Python libraries](#other-python-libraries)

### Seaborn

You can also use other Python libraries to generate plots. The Databricks Runtime includes the [seaborn](https://seaborn.pydata.org/) visualization library. To create a seaborn plot, import the library, create a plot, and pass the plot to the `display` function.

```python
import seaborn as sns
sns.set(style="white")

df = sns.load_dataset("iris")
g = sns.PairGrid(df, diag_sharey=False)
g.map_lower(sns.kdeplot)
g.map_diag(sns.kdeplot, lw=3)

g.map_upper(sns.regplot)

display(g.fig)
```

![Seaborn plot](<../../_media/seaborn_iris_66d685_6343f9.png>)

### Other Python libraries

- [Bokeh](https://learn.microsoft.com/en-us/azure/databricks/visualizations/bokeh)
- [Matplotlib](https://learn.microsoft.com/en-us/azure/databricks/visualizations/matplotlib)
- [Plotly](https://learn.microsoft.com/en-us/azure/databricks/visualizations/plotly)
