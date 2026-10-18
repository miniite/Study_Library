---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/eda_tutorial/06_Explore_and_visualize_the_data_usi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: EDA techniques using Databricks notebooks - Explore and visualize the data using Python libraries

[← Explore the data using the Databricks notebook output table](<05_Explore_the_data_using_the_Databri.md>) · [Next steps →](<07_Next_steps.md>) · section 6/7 of [Tutorial: EDA techniques using Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Conduct exploratory data analysis (EDA) in a Azure Databricks notebook with Python: load and clean data, explore with the output table, and visualize trends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial](https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Exploring data using visualizations is a fundamental aspect of EDA. Visualizations help to uncover patterns, trends, and relationships within the data that might not be immediately apparent through numerical analysis alone. Use libraries such as Plotly or Matplotlib for common visualization techniques including scatter plots, bar charts, line graphs, and histograms. These visual tools allow data scientists to identify anomalies, understand data distributions, and observe correlations between variables. For instance, scatter plots can highlight outliers, while time series plots can reveal trends and seasonality.

- [Create an array for unique countries](#create-an-array-for-unique-countries)
- [Chart emission trends for top 10 emitters (2000-2022)](#chart-emission-trends-for-top-10-emitters-2000-2022)
- [Filter and chart emissions by region](#filter-and-chart-emissions-by-region)
- [Calculate and graph renewable energy share growth](#calculate-and-graph-renewable-energy-share-growth)
- [Scatter plot: Show impact of renewable energy for top emitters](#scatter-plot-show-impact-of-renewable-energy-for-top-emitters)
- [Model projected global energy consumption](#model-projected-global-energy-consumption)

### Create an array for unique countries

Examine the countries included in the dataset by creating an array for unique countries. Creating an array shows you the entities listed as `country`.

```python
# Get the unique countries
unique_countries = df['country'].unique()
unique_countries
```

**Output:**

![Cell output showing unique countries array.](<../../_media/eda_countries_11c3a8_7bbb71.png>)

**Insight:**

The `country` column includes various entities, including World, High-income countries, Asia, and United States, that aren't always directly comparable. It could be more useful to filter the data by region.

### Chart emission trends for top 10 emitters (2000-2022)

Let's say you want to focus your investigation on the 10 countries with the highest greenhouse gas emissions in the 2000s. You can filter the data for the years you want to look at and the top 10 countries with the most emissions, then use plotly to create a line chart showing their emissions over time.

```python
import plotly.express as px

# Filter data to include only years from 2000 to 2022
filtered_data = df[(df['year'] >= 2000) & (df['year'] <= 2022)]

# Get the top 10 countries with the highest emissions in the filtered data
top_countries = filtered_data.groupby('country')['greenhouse_gas_emissions'].sum().nlargest(10).index

# Filter the data for those top countries
top_countries_data = filtered_data[filtered_data['country'].isin(top_countries)]

# Plot emissions trends over time for these countries
fig = px.line(top_countries_data, x='year', y='greenhouse_gas_emissions', color='country',
             title="Greenhouse Gas Emissions Trends for Top 10 Countries (2000 - 2022)")
fig.show()
```

**Output:**

![Chart showing greenhouse gas emissions trends for top 10 emitters from 2000 to 2022.](<../../_media/eda_emission_trends_top_10_8fe6b9_c20111.png>)

**Insight:**

Greenhouse gas emissions trended upwards from 2000-2022, with the exception of a few countries where emissions were relatively stable with a slight decline over that time frame.

### Filter and chart emissions by region

Filter out the data by region and calculate the total emissions for each region. Then plot the data as a bar chart:

```python
# Filter out regional entities
regions = ['Africa', 'Asia', 'Europe', 'North America', 'South America', 'Oceania']

# Calculate total emissions for each region
regional_emissions = df[df['country'].isin(regions)].groupby('country')['greenhouse_gas_emissions'].sum()

# Plot the comparison
fig = px.bar(regional_emissions, title="Greenhouse Gas Emissions by Region")
fig.show()
```

**Output:**

![Chart showing greenhouse gas emissions by region.](<../../_media/eda_emissions_by_region_ee5721_361afa.png>)

**Insight**:

Asia has the highest greenhouse gas emissions. Oceania, South America, and Africa produce the lowest greenhouse gas emissions.

### Calculate and graph renewable energy share growth

Create a new feature/column that calculates the renewable energy share as a ratio of the renewable energy consumption over the primary energy consumption. Then, rank the countries based on their average renewable energy share. For the top 10 countries, plot their renewable energy share over time:

```python
# Calculate the renewable energy share and save it as a new column called "renewable_share"
df['renewable_share'] = df['renewables_consumption'] / df['primary_energy_consumption']

# Rank countries by their average renewable energy share
renewable_ranking = df.groupby('country')['renewable_share'].mean().sort_values(ascending=False)

# Filter for countries leading in renewable energy share
leading_renewable_countries = renewable_ranking.head(10).index
leading_renewable_data = df[df['country'].isin(leading_renewable_countries)]
# filtered_data = df[(df['year'] >= 2000) & (df['year'] <= 2022)]
leading_renewable_data_filter=leading_renewable_data[(leading_renewable_data['year'] >= 2000) & (leading_renewable_data['year'] <= 2022)]
# Plot renewable share over time for top renewable countries
fig = px.line(leading_renewable_data_filter, x='year', y='renewable_share', color='country',
             title="Renewable Energy Share Growth Over Time for Leading Countries")
fig.show()
```

**Output:**

![Chart showing renewable energy share growth over time for the 10 countries leading in renewable energy.](<../../_media/eda_renewable_share_growth_6fa5cb_2080dd.png>)

**Insight:**

Norway and Iceland are leading the world in renewable energy, with more than half of their consumption coming from renewable energy.

Iceland and Sweden saw the largest growth in their renewable energy share. All countries saw occasional dips and rises, demonstrating how renewable energy share growth isn't necessarily linear. Middle Africa saw a dip in the early 2010s but bounced back in 2020.

### Scatter plot: Show impact of renewable energy for top emitters

Filter the data for the top 10 emitters, then use a scatter plot to look at renewable energy share vs. greenhouse gas emissions over time.

```python
# Select top emitters and calculate renewable share vs. emissions
top_emitters = df.groupby('country')['greenhouse_gas_emissions'].sum().nlargest(10).index
top_emitters_data = df[df['country'].isin(top_emitters)]

# Plot renewable share vs. greenhouse gas emissions over time
fig = px.scatter(top_emitters_data, x='renewable_share', y='greenhouse_gas_emissions',
                color='country', title="Impact of Renewable Energy on Emissions for Top Emitters")
fig.show()
```

**Output:**

![Chart showing impact of renewable energy on emissions for the top emitters.](<../../_media/eda_renewable_impact_e5f834_fa01ca.png>)

**Insight:**

As a country uses more renewable energy, it also has more greenhouse gas emissions, meaning that its total energy consumption rises faster than its renewable consumption. North America is an exception in that its greenhouse gas emissions stayed relatively constant throughout the years as its renewable share continued to increase.

### Model projected global energy consumption

Aggregate the global primary energy consumption by year, then build an autoregressive integrated moving average (ARIMA) model to project total global energy consumption for the next few years. Plot the historical and forecasted energy consumption using Matplotlib.

```python
import pandas as pd
from statsmodels.tsa.arima.model import ARIMA
import matplotlib.pyplot as plt

# Aggregate global primary energy consumption by year
global_energy = df[df['country'] == 'World'].groupby('year')['primary_energy_consumption'].sum()

# Build an ARIMA model for projection
model = ARIMA(global_energy, order=(1, 1, 1))
model_fit = model.fit()
forecast = model_fit.forecast(steps=10)  # Projecting for 10 years

# Plot historical and forecasted energy consumption
plt.plot(global_energy, label='Historical')
plt.plot(range(global_energy.index[-1] + 1, global_energy.index[-1] + 11), forecast, label='Forecast')
plt.xlabel("Year")
plt.ylabel("Primary Energy Consumption")
plt.title("Projected Global Energy Consumption")
plt.legend()
plt.show()
```

**Output:**

![Chart showing historical and projected global energy consumption.](<../../_media/eda_projected_consumption_af2da1_7e1582.png>)

**Insight:**

This model projects that global energy consumption will continue to rise.

## Example notebook

Use the following notebook to perform the steps in this article. For instructions on importing a notebook to a Azure Databricks workspace, see [Import a notebook](<../../20_Notebooks/notebook_export_import.md#import-notebook>).

#### Tutorial: EDA with global energy data

[Get notebook](https://docs.databricks.com/notebooks/source/eda-tutorial-global-energy.html)
