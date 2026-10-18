---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/datasources/07_Example_6_Authenticate_with_an_ext"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark custom data sources - Example 6: Authenticate with an external API

[← Example 5: Create a Google BigQuery streaming connector](<06_Example_5_Create_a_Google_BigQuery.md>) · [overview ↑](<_index.md>) · section 7/7 of [PySpark custom data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about PySpark custom data sources on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources](https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example demonstrates how to authenticate a PySpark data source with an external HTTP API using a Unity Catalog HTTP connection, so that the data source code never contains hardcoded tokens or credentials.

Note

Unity Catalog HTTP connection credential injection requires Databricks Runtime 18.1 or above.

### Step 1: Create an HTTP connection

Before implementing the data source, create an HTTP connection named `my_weather_api` in Unity Catalog and give users or groups `MANAGE` permission to it. Only users with the `MANAGE` permission on the connection can trigger credential injection.

Store the API token as a Databricks secret and reference it with the [`secret`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/secret) function rather than entering the literal token, so the credential never appears in the connection definition.

```sql
CREATE CONNECTION my_weather_api TYPE HTTP
OPTIONS (
    host 'https://api.openweathermap.org',
    base_path '/data/2.5',
    bearer_token secret('my_secret_scope', 'weather_api_token')
);

GRANT MANAGE ON CONNECTION my_weather_api TO `user@example.com`;
```

### Step 2: Implement the reader for a batch query

Next, implement the reader logic to fetch data from the REST API. The reader reads the injected `host`, `base_path`, and `bearer_token` values from its options, so no credentials appear in the code.

```python
from pyspark.sql.datasource import DataSource, DataSourceReader, InputPartition
from urllib.parse import quote
import urllib.error
import urllib.request
import json

class WeatherApiReader(DataSourceReader):
    def __init__(self, options):
        self.host = options["host"]
        self.base_path = options["base_path"]
        self.token = options["bearer_token"]
        # Every value in this `options` dictionary is a string.
        self.cities = options.get("cities", "Seattle,Portland,Denver").split(",")

    def partitions(self):
        return [InputPartition(city.strip()) for city in self.cities]

    def read(self, partition):
        city = partition.value
        # URL-encode the city so names with spaces or non-ASCII characters (for example, "New York" or "São Paulo") produce a valid query string.
        url = f"{self.host}{self.base_path}/weather?q={quote(city)}&units=metric"
        req = urllib.request.Request(url)
        req.add_header("Authorization", f"Bearer {self.token}")
        try:
            # Set a timeout so a slow or unresponsive API surfaces a controlled error instead of hanging the Spark task.
            with urllib.request.urlopen(req, timeout=30) as resp:
                data = json.loads(resp.read().decode())
        except (urllib.error.URLError, TimeoutError) as e:
            raise RuntimeError(f"Weather API request failed for {city}: {e}")
        # Validate the response shape before indexing so an error payload raises a clear message instead of a KeyError.
        try:
            main = data["main"]
            weather = data["weather"][0]
        except (KeyError, IndexError, TypeError):
            raise RuntimeError(f"Unexpected weather API response for {city}: {data}")
        yield (city, main["temp"], main["humidity"], weather["description"])
```

### Step 3: Define the example DataSource

Now define your new PySpark DataSource as a subclass of `DataSource` with a name, schema, and reader.

```python
class WeatherApiSource(DataSource):
    def __init__(self, options):
        self.options = options

    @classmethod
    def name(cls):
        return "weather_api"

    def schema(self):
        return "city STRING, temperature DOUBLE, humidity INT, description STRING"

    def reader(self, schema):
        return WeatherApiReader(self.options)
```

### Step 4: Register and use the data source

To use the data source, register it. Then reference the Unity Catalog HTTP connection with the `databricks.connection` option. The Spark driver automatically retrieves short-lived OAuth2 credentials from Unity Catalog and injects them (for example, `bearer_token`, `host`, and `base_path`) into the data source options map. Credential keys injected by Unity Catalog cannot be overridden, and options that are globally blocked, such as `host` and `port`, remain blocked and cannot be set by users.

```python
spark.dataSource.register(WeatherApiSource)

df = (
    spark.read.format("weather_api")
    .option("databricks.connection", "my_weather_api")   # Unity Catalog injects host, base_path, bearer_token
    .option("cities", "Seattle,Portland,Denver")         # user-defined option passes through
    .load()
)
df.show()
```

This example implements batch reads only. The same `databricks.connection` option also applies to streaming reads and writes when your data source implements the corresponding methods (`streamReader` or `simpleStreamReader` for streaming reads, and `writer` or `streamWriter` for writes).

## Additional resources

The Apache Spark community maintains example connectors that you can use as references when building your own data sources. These repositories are community-maintained and not supported by Databricks:

- [pyspark-data-sources](https://github.com/allisonwang-db/pyspark-data-sources): A collection of example PySpark custom data source connectors.
- [pyspark\_huggingface](https://github.com/huggingface/pyspark_huggingface): A custom data source connector for reading Hugging Face datasets.

## Troubleshooting

If the output is the following error, your compute does not support PySpark custom data sources. You must use Databricks Runtime 15.2 or above.

`Error: [UNSUPPORTED_FEATURE.PYTHON_DATA_SOURCE] The feature is not supported: Python data sources. SQLSTATE: 0A000`
