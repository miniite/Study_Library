---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/11_cluster_cluster_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.libraries

[← cluster](<10_cluster.md>) · [cluster - cluster.autoscale →](<12_cluster_cluster_autoscale.md>) · section 11/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

A list of libraries to install on the cluster. Installed via the Libraries API after the cluster is created.

*Added in Databricks CLI version 1.19.0*

Each item in the list is a `Library`:

| Key | Type | Description |
| --- | --- | --- |
| `cran` | Map | Specification of a CRAN library to be installed as part of the library. *Added in Databricks CLI version 0.229.0* |
| `jar` | String | URI of the JAR library to install. Supported URIs include Workspace paths, Unity Catalog Volumes paths, and S3 URIs. For example: `{ "jar": "/Workspace/path/to/library.jar" }`, `{ "jar" : "/Volumes/path/to/library.jar" }`, or `{ "jar": "s3://my-bucket/library.jar" }`. If S3 is used, make sure the cluster has read access on the library. You may need to launch the cluster with an IAM role to access the S3 URI. *Added in Databricks CLI version 0.229.0* |
| `maven` | Map | Specification of a Maven library to be installed. For example: `{ "coordinates": "org.jsoup:jsoup:1.7.2" }`. *Added in Databricks CLI version 0.229.0* |
| `pypi` | Map | Specification of a PyPI library to be installed. For example: `{ "package": "simplejson" }`. *Added in Databricks CLI version 0.229.0* |
| `requirements` | String | URI of the requirements.txt file to install. Only Workspace paths and Unity Catalog Volumes paths are supported. For example: `{ "requirements": "/Workspace/path/to/requirements.txt" }` or `{ "requirements" : "/Volumes/path/to/requirements.txt" }`. *Added in Databricks CLI version 0.229.0* |
| `whl` | String | URI of the wheel library to install. Supported URIs include Workspace paths, Unity Catalog Volumes paths, and S3 URIs. For example: `{ "whl": "/Workspace/path/to/library.whl" }`, `{ "whl" : "/Volumes/path/to/library.whl" }`, or `{ "whl": "s3://my-bucket/library.whl" }`. If S3 is used, make sure the cluster has read access on the library. You may need to launch the cluster with an IAM role to access the S3 URI. *Added in Databricks CLI version 0.229.0* |
