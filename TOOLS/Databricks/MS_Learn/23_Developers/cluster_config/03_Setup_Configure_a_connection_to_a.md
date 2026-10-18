---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_config/03_Setup_Configure_a_connection_to_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration for Databricks Connect - Setup + Configure a connection to a cluster - A Databricks configuration profile

[← Setup + Configure a connection to a cluster - The `DatabricksSession` class's `remote()` method](<02_Setup_Configure_a_connection_to_a.md>) · [Setup + Configure a connection to a cluster - The `DATABRICKS_CONFIG_PROFILE` environment variable →](<04_Setup_Configure_a_connection_to_a.md>) · section 3/7 of [Compute configuration for Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about configuring compute for Databricks Connect. Databricks Connect allows you to connect popular IDEs, notebook servers, and other custom applications to Azure Databricks clusters or serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For this option, create or identify an Azure Databricks [configuration profile](<../config_profiles.md>) containing the field `cluster_id` and any other fields that are necessary for the [Databricks authentication type](<../auth.md#auth-types>) that you want to use.

The required configuration profile fields for each authentication type are as follows:

- For Azure Databricks [personal access token authentication](<../pat/_index.md>): `host` and `token`.
- For [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>) (where supported): `host`, `client_id`, and `client_secret`.
- For [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>) (where supported): `host`.
- For [Microsoft Entra ID (formerly Azure Active Directory) service principal authentication](<../azure_sp/_index.md>): `host`, `azure_tenant_id`, `azure_client_id`, `azure_client_secret`, and possibly `azure_workspace_resource_id`.
- For [Azure CLI authentication](<../azure_cli/_index.md>): `host`.
- For [Azure managed identities authentication](<../azure_mi/_index.md>) (where supported): `host`, `azure_use_msi`, `azure_client_id`, and possibly `azure_workspace_resource_id`.

Then set the name of this configuration profile through the configuration class.

You can specify `cluster_id` in a couple of ways:

- Include the `cluster_id` field in your configuration profile, and then just specify the configuration profile's name.
- Specify the configuration profile name along with the `cluster_id` field.

If you have already set the `DATABRICKS_CLUSTER_ID` environment variable with the cluster's ID, you do not also need to specify `cluster_id`.

The code for each of these approaches is as follows:

#### Python

```python
# Include the cluster_id field in your configuration profile, and then
# just specify the configuration profile's name:
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.profile("<profile-name>").getOrCreate()
```

#### Scala

```scala
// Include the cluster_id field in your configuration profile, and then
// just specify the configuration profile's name:
import com.databricks.connect.DatabricksSession
import com.databricks.sdk.core.DatabricksConfig

val config = new DatabricksConfig()
    .setProfile("<profile-name>")
    val spark = DatabricksSession.builder()
    .sdkConfig(config)
    .getOrCreate()
```

#### Python

```python
# Specify the configuration profile name along with the cluster_id field.
# In this example, retrieve_cluster_id() assumes some custom implementation that
# you provide to get the cluster ID from the user or from some other
# configuration store:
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
