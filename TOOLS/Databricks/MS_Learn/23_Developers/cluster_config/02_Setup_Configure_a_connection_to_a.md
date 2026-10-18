---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_config/02_Setup_Configure_a_connection_to_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration for Databricks Connect - Setup + Configure a connection to a cluster - The `DatabricksSession` class's `remote()` method

[← Setup + Configure a connection to a cluster](<01_Setup_Configure_a_connection_to_a.md>) · [Setup + Configure a connection to a cluster - A Databricks configuration profile →](<03_Setup_Configure_a_connection_to_a.md>) · section 2/7 of [Compute configuration for Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about configuring compute for Databricks Connect. Databricks Connect allows you to connect popular IDEs, notebook servers, and other custom applications to Azure Databricks clusters or serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For this option, which applies to [Authenticate with Azure Databricks personal access tokens (legacy)](<../pat/_index.md>) only, specify the workspace instance name, the Azure Databricks personal access token, and the ID of the cluster.

You can initialize the `DatabricksSession` class in several ways:

- Set the `host`, `token`, and `cluster_id` fields in `DatabricksSession.builder.remote()`.
- Use the Databricks SDK's `Config` class.
- Specify a Databricks configuration profile along with the `cluster_id` field.

Instead of specifying these connection properties in your code, Databricks recommends configuring properties through environment variables or configuration files, as described throughout this section. The following code examples assume that you provide some implementation of the proposed `retrieve_*` functions to get the necessary properties from the user or from some other configuration store, such as [Azure KeyVault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview).

The code for each of these approaches is as follows:

#### Python

```python
# Set the host, token, and cluster_id fields in DatabricksSession.builder.remote.
# If you have already set the DATABRICKS_CLUSTER_ID environment variable with the
# cluster's ID, you do not also need to set the cluster_id field here.
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.remote(
host       = f"https://{retrieve_workspace_instance_name()}",
token      = retrieve_token(),
cluster_id = retrieve_cluster_id()
).getOrCreate()
```

#### Scala

```scala
// Set the host, token, and clusterId fields in DatabricksSession.builder.
// If you have already set the DATABRICKS_CLUSTER_ID environment variable with the
// cluster's ID, you do not also need to set the clusterId field here.
import com.databricks.connect.DatabricksSession

val spark = DatabricksSession.builder()
    .host(retrieveWorkspaceInstanceName())
    .token(retrieveToken())
    .clusterId(retrieveClusterId())
    .getOrCreate()
```

#### Python

```python
# Use the Databricks SDK's Config class.
# If you have already set the DATABRICKS_CLUSTER_ID environment variable with the
# cluster's ID, you do not also need to set the cluster_id field here.
from databricks.connect import DatabricksSession
from databricks.sdk.core import Config

config = Config(
host       = f"https://{retrieve_workspace_instance_name()}",
token      = retrieve_token(),
cluster_id = retrieve_cluster_id()
)

spark = DatabricksSession.builder.sdkConfig(config).getOrCreate()
```

#### Scala

```scala
// Use the Databricks SDK's Config class.
// If you have already set the DATABRICKS_CLUSTER_ID environment variable with the
// cluster's ID, you do not also need to set the clusterId field here.
import com.databricks.connect.DatabricksSession
import com.databricks.sdk.core.DatabricksConfig

val config = new DatabricksConfig()
    .setHost(retrieveWorkspaceInstanceName())
    .setToken(retrieveToken())
val spark = DatabricksSession.builder()
    .sdkConfig(config)
    .clusterId(retrieveClusterId())
    .getOrCreate()
```

#### Python

```python
# Specify a Databricks configuration profile along with the `cluster_id` field.
# If you have already set the DATABRICKS_CLUSTER_ID environment variable with the
# cluster's ID, you do not also need to set the cluster_id field here.
from databricks.connect import DatabricksSession
from databricks.sdk.core import Config

config = Config(
profile    = "<profile-name>",
cluster_id = retrieve_cluster_id()
)

spark = DatabricksSession.builder.sdkConfig(config).getOrCreate()
```

#### Scala

```scala
// Specify a Databricks configuration profile along with the clusterId field.
// If you have already set the DATABRICKS_CLUSTER_ID environment variable with the
// cluster's ID, you do not also need to set the clusterId field here.
import com.databricks.connect.DatabricksSession
import com.databricks.sdk.core.DatabricksConfig

val config = new DatabricksConfig()
    .setProfile("<profile-name>")
val spark = DatabricksSession.builder()
    .sdkConfig(config)
    .clusterId(retrieveClusterId())
    .getOrCreate()
```
