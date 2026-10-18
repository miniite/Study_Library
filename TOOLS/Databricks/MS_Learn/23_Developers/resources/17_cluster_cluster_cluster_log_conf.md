---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/17_cluster_cluster_cluster_log_conf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.cluster\_log\_conf

[← cluster - cluster.gcp\_attributes](<16_cluster_cluster_gcp_attributes.md>) · [cluster - cluster.docker\_image →](<18_cluster_cluster_docker_image.md>) · section 17/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The configuration for delivering Spark logs to a long-term storage destination.

| Key | Type | Description |
| --- | --- | --- |
| `dbfs` | Map | DBFS location for cluster log delivery. See [dbfs](#cluster-cluster_log_conf-dbfs). |
| `s3` | Map | S3 location for cluster log delivery. See [s3](#cluster-cluster_log_conf-s3). |
| `volumes` | Map | Volumes location for cluster log delivery. See [volumes](#cluster-cluster_log_conf-volumes). |

#### cluster.cluster\_log\_conf.dbfs

**`Type: Map`**

DBFS location for cluster log delivery.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The DBFS path for cluster log delivery (for example, `dbfs:/cluster-logs`). |

#### cluster.cluster\_log\_conf.s3

**`Type: Map`**

S3 location for cluster log delivery.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The S3 URI for cluster log delivery (for example, `s3://my-bucket/cluster-logs`). |
| `region` | String | The AWS region of the S3 bucket. |
| `endpoint` | String | The S3 endpoint URL (optional). |
| `enable_encryption` | Boolean | Whether to enable encryption for cluster logs. |
| `encryption_type` | String | The encryption type. Valid values include `SSE_S3`, `SSE_KMS`. |
| `kms_key` | String | The KMS key ARN for encryption (when using `SSE_KMS`). |
| `canned_acl` | String | The canned ACL to apply to cluster logs. |

#### cluster.cluster\_log\_conf.volumes

**`Type: Map`**

Volumes location for cluster log delivery.

| Key | Type | Description |
| --- | --- | --- |
| `destination` | String | The volume path for cluster log delivery (for example, `/Volumes/catalog/schema/volume/cluster_log`). |
