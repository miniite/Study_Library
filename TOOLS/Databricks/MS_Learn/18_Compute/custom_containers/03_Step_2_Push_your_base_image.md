---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers/03_Step_2_Push_your_base_image"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for dedicated compute - Step 2: Push your base image

[← Step 1: Build your base](<02_Step_1_Build_your_base.md>) · [Step 3: Launch your compute →](<04_Step_3_Launch_your_compute.md>) · section 3/5 of [Databricks Container Services for dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Databricks Container Services runs compute from a custom Docker image for full control over system libraries, a locked-down environment, and Docker CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Push your custom base image to a Docker registry. This process is supported using the following registries:

- [Docker Hub](https://hub.docker.com/) with no auth or basic auth.
- [Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/) with basic auth.

Other Docker registries that support no auth or basic auth are also expected to work.

Note

If you use Docker Hub for your Docker registry, be sure to check that rate limits accommodate the amount of compute that you expect to launch in a six-hour period. These rate limits are different for anonymous users, authenticated users without a paid subscription, and paid subscriptions. See [the Docker documentation](https://docs.docker.com/docker-hub/download-rate-limit/) for details. If this limit is exceeded, you will get a “429 Too Many Requests” response.
