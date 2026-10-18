---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/legacy_visualizations/07_Visualizations_in_R"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy visualizations - Visualizations in R

[← Visualizations in Python](<06_Visualizations_in_Python.md>) · [overview ↑](<_index.md>) · section 7/7 of [Legacy visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about legacy visualizations in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations](https://learn.microsoft.com/en-us/azure/databricks/visualizations/legacy-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To plot data in R, use the `display` function as follows:

```r
library(SparkR)
diamonds_df <- read.df("/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv", source = "csv", header="true", inferSchema = "true")

display(arrange(agg(groupBy(diamonds_df, "color"), "price" = "avg"), "color"))
```

You can use the default R [plot](https://www.rdocumentation.org/packages/graphics/versions/3.6.2/topics/plot) function.

```r
fit <- lm(Petal.Length ~., data = iris)
layout(matrix(c(1,2,3,4),2,2)) # optional 4 graphs/page
plot(fit)
```

![R default plot](<../../_media/r_iris_3a3be7_7037a2.png>)

You can also use any R visualization package. The R notebook captures the resulting plot as a `.png` and displays it inline.

### In this section:

- [Lattice](#lattice)
- [DandEFA](#dandefa)
- [Plotly](#plotly)
- [Other R libraries](#other-r-libraries)

### Lattice

The [Lattice](https://www.statmethods.net/advgraphs/trellis.html) package supports trellis graphs—graphs that display a variable or the relationship between variables, conditioned on one or more other variables.

```r
library(lattice)
xyplot(price ~ carat | cut, diamonds, scales = list(log = TRUE), type = c("p", "g", "smooth"), ylab = "Log price")
```

![R Lattice plot](<../../_media/r_lattice_dccb81_e64845.png>)

### DandEFA

The [DandEFA](https://www.rdocumentation.org/packages/DandEFA/versions/1.6) package supports dandelion plots.

```r
install.packages("DandEFA", repos = "https://cran.us.r-project.org")
library(DandEFA)
data(timss2011)
timss2011 <- na.omit(timss2011)
dandpal <- rev(rainbow(100, start = 0, end = 0.2))
facl <- factload(timss2011,nfac=5,method="prax",cormeth="spearman")
dandelion(facl,bound=0,mcex=c(1,1.2),palet=dandpal)
facl <- factload(timss2011,nfac=8,method="mle",cormeth="pearson")
dandelion(facl,bound=0,mcex=c(1,1.2),palet=dandpal)
```

![R DandEFA plot](<../../_media/r_daefa_0c3cfe_7ac14f.png>)

### Plotly

The [Plotly](https://plotly.com/r/) R package relies on [htmlwidgets for R](https://www.htmlwidgets.org/).
For installation instructions and a notebook, see [htmlwidgets](https://learn.microsoft.com/en-us/azure/databricks/visualizations/htmlwidgets).

### Other R libraries

- [ggplot2](https://learn.microsoft.com/en-us/azure/databricks/visualizations/ggplot2)
- [htmlwidgets](https://learn.microsoft.com/en-us/azure/databricks/visualizations/htmlwidgets)

## Visualizations in Scala

To plot data in Scala, use the `display` function as follows:

```scala
val diamonds_df = spark.read.format("csv").option("header","true").option("inferSchema","true").load("/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv")

display(diamonds_df.groupBy("color").avg("price").orderBy("color"))
```

## Deep dive notebooks for Python and Scala

For a deep dive into Python visualizations, see the notebook:

- [Visualization deep dive in Python](https://learn.microsoft.com/en-us/azure/databricks/visualizations/charts-and-graphs-python)

For a deep dive into Scala visualizations, see the notebook:

- [Visualization deep dive in Scala](https://learn.microsoft.com/en-us/azure/databricks/visualizations/charts-and-graphs-scala)
