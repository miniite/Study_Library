---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/ipywidgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipywidgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ipywidgets in Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipywidgets)

<!-- explainer:start -->
> **From Microsoft Learn** - Use ipywidgets in Databricks Python notebooks to build interactive interfaces with sliders, text boxes, checkboxes, and layout controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipywidgets](https://learn.microsoft.com/en-us/azure/databricks/notebooks/ipywidgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[ipywidgets](https://ipywidgets.readthedocs.io/en/7.7.0/) are visual elements that allow users to specify parameter values in notebook cells. You can use ipywidgets to make your Databricks Python notebooks interactive.

The ipywidgets package includes over [30 different controls](https://ipywidgets.readthedocs.io/en/7.7.0/examples/Widget%20List.html), including form controls such as sliders, text boxes, and checkboxes, as well as layout controls such as tabs, accordions, and grids. Using these elements, you can build graphical user interfaces to interface with your notebook code.

Note

- To determine the version of ipywidgets that your cluster supports, refer to the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for the Databricks Runtime version of your cluster.
- Some ipywidgets do not work in Databricks Runtime 15.0.
- For information about Databricks widgets, see [Databricks widgets](<widgets/_index.md>). For guidelines on when to use Databricks widgets or ipywidgets, see [Best practices for using ipywidgets and Databricks widgets](#best-practices).

## Requirements

- ipywidgets are available in preview in Databricks Runtime 11.0 through Databricks Runtime 12.2 LTS, and are generally available in Databricks Runtime 13.0 and above. Support for Unity Catalog tables is available in Databricks Runtime 12.2 LTS and above on Unity Catalog-enabled clusters.
- To use ipywidgets on Databricks, your browser must be able to access the `databricks-dev-cloudfront.dev.databricks.com` domain.

By default, ipywidgets occupies port 6062. With Databricks Runtime 11.3 LTS and above, if you run into conflicts with third-party integrations such as Datadog, you can change the port using the following [Spark config](<../18_Compute/configure/10_Advanced_settings.md#spark-configuration>):

`spark.databricks.driver.ipykernel.commChannelPort <port-number>`

For example:

`spark.databricks.driver.ipykernel.commChannelPort 1234`

The Spark config must be set when the cluster is created.

## Example: Create an interactive histogram with a slider

The following code creates a histogram with a slider that can take on values between 3 and 10. The value of the widget determines the number of bins in the histogram. As you move the slider, the histogram updates immediately. See [the ipywidgets example notebook](#example-notebooks) to try this out.

```python
import ipywidgets as widgets
from ipywidgets import interact

# Load a dataset
sparkDF = spark.read.csv("/databricks-datasets/bikeSharing/data-001/day.csv", header="true", inferSchema="true")

# In this code, `(bins=(3, 10)` defines an integer slider widget that allows values between 3 and 10.
@interact(bins=(3, 10))
def plot_histogram(bins):
  pdf = sparkDF.toPandas()
  pdf.hist(column='temp', bins=bins)
```

The following code creates an integer slider that can take on values between 0 and 10. The default value is 5. To access the value of the slider in your code, use `int_slider.value`.

```python
import ipywidgets as widgets

int_slider = widgets.IntSlider(max=10, value=5)
int_slider
```

The following code loads and displays a sample dataframe from a table in Unity Catalog. Support for Unity Catalog tables is available with Databricks Runtime 12.1 and above on Unity Catalog-enabled clusters.

```python
import ipywidgets as widgets

# Create button widget. Clicking this button loads a sampled dataframe from UC table.
button = widgets.Button(description="Load dataframe sample")

# Output widget to display the loaded dataframe
output = widgets.Output()

def load_sample_df(table_name):
  return spark.sql(f"SELECT * FROM {table_name} LIMIT 1000")

def on_button_clicked(_):
    with output:
      output.clear_output()
      df = load_sample_df('<catalog>.<schema>.<table>')
      print(df.toPandas())

# Register the button's callback function to query UC and display results to the output widget
button.on_click(on_button_clicked)

display(button, output)
```

## Notebook example: ipywidgets

The following notebook shows some examples of using ipywidgets in notebooks.

#### ipywidgets example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/ipywidgets.html)

## Notebook example: ipywidgets advanced example

The following notebook shows a more complex example using ipywidgets to create an interactive map.

#### Advanced example: maps with ipywidgets

[Get notebook](https://docs.databricks.com/notebooks/source/ipywidgets-adv.html)

## Best practices for using ipywidgets and Databricks widgets

To add interactive controls to Python notebooks, Databricks recommends using ipywidgets. For notebooks in other languages, use [Databricks widgets](<widgets/_index.md>).

You can use Databricks widgets to [pass parameters between notebooks](<widgets/_index.md>) and to pass parameters to jobs; ipywidgets do not support these scenarios.

## Which third-party Jupyter widgets are supported in Databricks?

Databricks provides best-effort support for third-party widgets, such as [ipyleaflet](https://github.com/jupyter-widgets/ipyleaflet), [bqplot](https://github.com/bqplot/bqplot), and [VegaFusion](https://github.com/vegafusion/vegafusion). However, some third-party widgets aren't supported. For a list of the widgets that have been tested in Azure Databricks notebooks, contact your Azure Databricks account team.

## Limitations

See [Known limitations of Databricks notebooks](<notebook_limitations.md>) for more information.
