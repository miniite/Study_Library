---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_config/05_Setup_Configure_a_connection_to_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration for Databricks Connect - Setup + Configure a connection to a cluster - An environment variable for each configuration property

[← Setup + Configure a connection to a cluster - The `DATABRICKS_CONFIG_PROFILE` environment variable](<04_Setup_Configure_a_connection_to_a.md>) · [Setup + Configure a connection to a cluster - A Databricks configuration profile named `DEFAULT` →](<06_Setup_Configure_a_connection_to_a.md>) · section 5/7 of [Compute configuration for Databricks Connect](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about configuring compute for Databricks Connect. Databricks Connect allows you to connect popular IDEs, notebook servers, and other custom applications to Azure Databricks clusters or serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For this option, set the `DATABRICKS_CLUSTER_ID` environment variable and any other environment variables that are necessary for the [Databricks authentication type](<../auth.md#auth-types>) that you want to use.

The required environment variables for each authentication type are as follows:

- For Azure Databricks [personal access token authentication](<../pat/_index.md>): `DATABRICKS_HOST` and `DATABRICKS_TOKEN`.
- For [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>) (where supported): `DATABRICKS_HOST`, `DATABRICKS_CLIENT_ID`, and `DATABRICKS_CLIENT_SECRET`.
- For [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>) (where supported): `DATABRICKS_HOST`.
- For [Microsoft Entra ID (formerly Azure Active Directory) service principal authentication](<../azure_sp/_index.md>): `DATABRICKS_HOST`, `ARM_TENANT_ID`, `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, and possibly `DATABRICKS_AZURE_RESOURCE_ID`.
- For [Azure CLI authentication](<../azure_cli/_index.md>): `DATABRICKS_HOST`.
- For [Azure managed identities authentication](<../azure_mi/_index.md>) (where supported): `DATABRICKS_HOST`, `ARM_USE_MSI`, `ARM_CLIENT_ID`, and possibly `DATABRICKS_AZURE_RESOURCE_ID`.

Then initialize the `DatabricksSession` class:

#### Python

```python
from databricks.connect import DatabricksSession

spark = DatabricksSession.builder.getOrCreate()
```

#### Scala

```scala
import com.databricks.connect.DatabricksSession

val spark = DatabricksSession.builder().getOrCreate()
```
