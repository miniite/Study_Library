---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_config/07_Configure_a_connection_to_serverle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration for Databricks Connect - Configure a connection to serverless compute

[← Setup + Configure a connection to a cluster - A Databricks configuration profile named `DEFAULT`](<06_Setup_Configure_a_connection_to_a.md>) · [overview ↑](<_index.md>) · section 7/7 of [Compute configuration for Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about configuring compute for Databricks Connect. Databricks Connect allows you to connect popular IDEs, notebook servers, and other custom applications to Azure Databricks clusters or serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Connect for Python and Scala support connecting to serverless compute. To use this feature, version requirements for connecting to serverless must be met. See [Databricks Connect usage requirements](<../requirements.md>).

Important

This feature has the following limitations:

- Databricks Connect for Scala support for serverless compute is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).
- The Databricks Connect version and the version of Python or Scala must be compatible. See [Databricks Connect versions](<../requirements.md#versions>).
- All of the limitations of [Databricks Connect for Python](<../limitations.md>) or [Databricks Connect for Scala](<../limitations_e0aa71.md>).
- All of the [serverless compute limitations](<../../18_Compute/limitations/_index.md>)

For Python, you can configure a connection to serverless compute in your local environment:

- Set the local environment variable `DATABRICKS_SERVERLESS_COMPUTE_ID` to `auto`. If this environment variable is set, Databricks Connect ignores the `cluster_id`.
- In a local Databricks [configuration profile](<../config_profiles.md>), set `serverless_compute_id = auto`, then reference that profile from your code.

  ```
  [DEFAULT]
  host = https://my-workspace.cloud.databricks.com/
  serverless_compute_id = auto
  token = dapi123...
  ```

Or for Python or Scala:

### Python

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.serverless().getOrCreate()
```

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.remote(serverless=True).getOrCreate()
```

### Scala

```scala
import com.databricks.connect.DatabricksSession

val spark = DatabricksSession.builder.serverless().getOrCreate()
```

## Validate the connection to Databricks

To validate that your environment, default credentials, and connection to compute are correctly set up for Databricks Connect, run the `databricks-connect test` command:

```bash
databricks-connect test
```

This command fails with a non-zero exit code and a corresponding error message when it detects any incompatibility in the setup, such as when the Databricks Connect version is incompatible with the Databricks serverless compute version. For Databricks Connect version support information, see [Databricks Connect versions](<../requirements.md#versions>).

In Databricks Connect 14.3 and above, you can also validate your environment using `validateSession()`:

```
DatabricksSession.builder.validateSession(True).getOrCreate()
```

## Disabling Databricks Connect

Databricks Connect (and the underlying Spark Connect) services can be disabled on any given cluster.

To disable the Databricks Connect service, set the following [Spark configuration](<../../18_Compute/configure/10_Advanced_settings.md#spark-configuration>) on the cluster.

```
spark.databricks.service.server.enabled false
```
