---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_apps/02_Step_5_Modify_the_app_and_test_loc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Develop a Databricks app locally with Databricks Connect - Step 5: Modify the app and test locally

[← Requirements](<01_Requirements.md>) · [Step 6: Redeploy the app →](<03_Step_6_Redeploy_the_app.md>) · section 2/3 of [Tutorial: Develop a Databricks app locally with Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Complete a tutorial that demonstrates how to develop a Databricks app that uses Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Customize and develop your app locally.

1. Update `app.py` to read data from Databricks using Databricks Connect and leverage Apache Spark to perform data transformations. Also, add code to make the data interactive, add a styling option, and allow data uploads.

   ```python
   # app.py

   import pandas as pd
   from dash import Dash, dcc, html
   import plotly.express as px
   import dash_bootstrap_components as dbc
   from databricks.connect.session import DatabricksSession
   from pyspark.sql.functions import col

   spark = DatabricksSession.builder.serverless().getOrCreate()
   # Data transformations with Spark in Python
   df = (spark.read.table("samples.nyctaxi.trips")
           .select('trip_distance', 'fare_amount')
           .filter(col('trip_distance') < 10)
           .limit(1000))

   chart_data = df.toPandas()

   # Initialize the Dash app with Bootstrap styling
   dash_app = Dash(__name__, external_stylesheets=[dbc.themes.BOOTSTRAP])

   # Define the app layout
   dash_app.layout = dbc.Container([
       dbc.Row([dbc.Col(html.H1('Trip cost by distance'), width=12)]),
       dcc.Graph(
           id='fare-scatter',
           figure=px.scatter(chart_data, x='trip_distance', y='fare_amount',
               labels={'trip_distance': 'Trip distance (miles)', 'fare_amount': 'Fare amount (USD)'},
               template='simple_white'),
           style={'height': '500px', 'width': '1000px'}
       )
   ], fluid=True)

   if __name__ == '__main__':
       dash_app.run(debug=True)
   ```
2. Run and test your app locally. You can use either Python or the Databricks CLI to run it.

   - Run the Python app.

     ```bash
     python app.py
     ```

     Navigate to `http://127.0.0.1:8050/` in a browser window to view the app.
   - Or use the `databricks apps run-local` command to run and debug the app. This command installs all dependencies and prepares the virtual environment, then starts the app and the debugger on port 5678.

     ```bash
     databricks apps run-local --prepare-environment --debug
     ```

     Navigate to <http://localhost:8001> in a browser window to view the app.

     To set breakpoints in Visual Studio Code, install the Python debugger extension, then go to **Run** > **Start Debugging** > **Remote Attach**.

![View the trip cost app locally](<../../_media/dash_trip_cost_app_57c12b_4700f4.png>)
