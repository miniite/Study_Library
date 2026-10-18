---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers_standard/03_Step_3_Push_your_image_to_a_regist"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for standard compute - Step 3: Push your image to a registry

[← Step 2: Build your custom image](<02_Step_2_Build_your_custom_image.md>) · [Step 4: Launch your compute →](<04_Step_4_Launch_your_compute.md>) · section 3/6 of [Databricks Container Services for standard compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to customize Azure Databricks standard compute with Docker images using Databricks Container Services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, push your image to a Docker registry. Databricks Container Services supports the same registries on both standard and dedicated compute:

- [Docker Hub](https://hub.docker.com/) with no authentication or basic authentication.
- [Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/) with basic authentication.

Other registries that support no authentication or basic authentication should also work. Basic authentication uses your registry username and password.

For best image-pull performance, use a registry in the same cloud and region as your Azure Databricks workspace.

```bash
echo "$REGISTRY_PASSWORD" | docker login -u <registry-username> --password-stdin <registry-url>
docker push <registry-url>/<project>[/<repo>]:<tag>
```

Note

If you use Docker Hub, check that your rate limits accommodate the compute you expect to launch in a six-hour period. See [the Docker documentation](https://docs.docker.com/docker-hub/download-rate-limit/) for details. If this limit is exceeded, requests return `429 Too Many Requests`.
