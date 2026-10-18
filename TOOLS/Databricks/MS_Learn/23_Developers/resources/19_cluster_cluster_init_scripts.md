---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/19_cluster_cluster_init_scripts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.init\_scripts

[← cluster - cluster.docker\_image](<18_cluster_cluster_docker_image.md>) · [cluster - cluster.driver\_node\_type\_flexibility →](<20_cluster_cluster_driver_node_type_f.md>) · section 19/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The configuration for storing init scripts. At least one location type must be specified.

| Key | Type | Description |
| --- | --- | --- |
| `dbfs` | Map | DBFS location of init script. See [dbfs](#cluster-init_scripts-dbfs). |
| `workspace` | Map | Workspace location of init script. See [workspace](#cluster-init_scripts-workspace). |
| `s3` | Map | S3 location of init script. See [s3](#cluster-init_scripts-s3). |
| `abfss` | Map | ABFSS location of init script. See [abfss](#cluster-init_scripts-abfss). |
| `gcs` | Map | GCS location of init script. See [gcs](#cluster-init_scripts-gcs). |
| `volumes` | Map | Unity Catalog Volumes location of init script. See [volumes](#cluster-init_scripts-volumes). |

#### cluster.init\_scripts.dbfs

**`Type: Map`**

DBFS location of init script.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The DBFS path of the init script. |

#### cluster.init\_scripts.workspace

**`Type: Map`**

Workspace location of init script.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The workspace path of the init script. |

#### cluster.init\_scripts.s3

**`Type: Map`**

S3 location of init script.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The S3 URI of the init script. |
| `region` | String | The AWS region of the S3 bucket. |
| `endpoint` | String | The S3 endpoint URL (optional). |

#### cluster.init\_scripts.abfss

**`Type: Map`**

ABFSS location of init script.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The ABFSS path of the init script. |

#### cluster.init\_scripts.gcs

**`Type: Map`**

GCS location of init script.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The GCS path of the init script. |

#### cluster.init\_scripts.volumes

**`Type: Map`**

Volumes location of init script.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The Unity Catalog Volumes path of the init script. |
