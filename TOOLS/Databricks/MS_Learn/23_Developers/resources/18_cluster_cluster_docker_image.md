---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/18_cluster_cluster_docker_image"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.docker\_image

[← cluster - cluster.cluster\_log\_conf](<17_cluster_cluster_cluster_log_conf.md>) · [cluster - cluster.init\_scripts →](<19_cluster_cluster_init_scripts.md>) · section 18/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The custom Docker image configuration.

| Key | Type | Description |
| --- | --- | --- |
| `url` | String | URL of the Docker image. |
| `basic_auth` | Map | Basic authentication for Docker repository. See [basic\_auth](#cluster-docker_image-basic_auth). |

#### cluster.docker\_image.basic\_auth

**`Type: Map`**

Basic authentication for Docker repository.

| Key | Type | Description |
| --- | --- | --- |
| `username` | String | The username for Docker registry authentication. |
| `password` | String | The password for Docker registry authentication. |
