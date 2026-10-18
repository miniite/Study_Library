---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers_standard/04_Step_4_Launch_your_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for standard compute - Step 4: Launch your compute

[← Step 3: Push your image to a registry](<03_Step_3_Push_your_image_to_a_regist.md>) · [Use Databricks Container Services with an instance pool →](<05_Use_Databricks_Container_Services.md>) · section 4/6 of [Databricks Container Services for standard compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to customize Azure Databricks standard compute with Docker images using Databricks Container Services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can launch compute that uses your custom image using the UI or API. The following requirements must be met:

- The compute access mode must be **Standard** (in the API, set `data_security_mode` to `DATA_SECURITY_MODE_STANDARD`). If the compute is set to **Dedicated** access mode, a different version of Databricks Container Services is used, which expects a different base image and will fail to launch with the base image you built.
- The Databricks Runtime version must be **18 LTS** or above. Be sure to select **18 LTS**, not **18.0**, **18.1**, or **18.2**.
- The Databricks Runtime version must meet the [minimum requirement for your base image](#requirements).

Note

To launch against an [instance pool](<../pools.md>), the pool must be created with `preloaded_docker_images` set, and the cluster's `docker_image` must match. See [Use Databricks Container Services with an instance pool](#pools) before launching.

### Launch your compute using the UI

1. On the [Create compute page](<../configure/_index.md>), set **Access mode** to **Standard** and select a **Databricks Runtime** that meets the [minimum requirement for your base image](#requirements).
2. Under **Advanced**, select the **Docker** tab.
3. Select **Use your own Docker container**.
4. In the **Docker Image URL** field, enter your custom image.

   | Registry | Tag format |
   | --- | --- |
   | Docker Hub | `<organization>/<repository>:<tag>` (for example: `databricksruntime/environment:v6-standard`) |
   | Azure Container Registry | `<your-registry-name>.azurecr.io/<repository-name>:<tag>` |
5. Select the authentication type. See [Docker image authentication](#auth).

Note

If you do not see the **Docker** settings when you create compute, Databricks Container Services might not be enabled in your workspace. A workspace admin must enable it before any user can specify a Docker image. See [Step 1: Enable Databricks Container Services for standard compute](#enable).

### Launch your compute using the API

The following example API call creates standard compute with a `v6-standard` custom image on Databricks Runtime 19. Set `data_security_mode` to `DATA_SECURITY_MODE_STANDARD`. The `spark_version` must meet the [minimum requirement for your base image](#requirements).

```bash
databricks clusters create \
--cluster-name <cluster-name> \
--node-type-id Standard_DS3_v2 \
--json '{
  "num_workers": 1,
  "docker_image": {
    "url": "<docker-registry-image-url>",
    "basic_auth": {
      "username": "<docker-registry-username>",
      "password": "<docker-registry-password>"
    }
  },
  "spark_version": "19.x-scala2.13",
  "data_security_mode": "DATA_SECURITY_MODE_STANDARD"
}'
```

### Docker image authentication

Authentication requirements depend on your Docker image type. You can also use secrets to store authentication usernames and passwords. See [Use secrets for authentication](#secrets).

- For public Docker images, you do not need to include authentication information. In the UI, set **Authentication** to **Default**. For the API call, *do not* include the `basic_auth` fields.
- For private Docker images, authenticate using a service principal ID and password (or applicable secrets) as the username and password.
- For Azure Container Registry, authenticate using a service principal ID and password (or applicable secrets) as the username and password. See [Azure Container Registry service principal authentication documentation](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-auth-service-principal) for information about creating the service principal.

### Use secrets for authentication

Databricks Container Service supports using secrets for authentication. When creating your compute resource in the UI, use the **Authentication** field to select **Username and password**, then instead of entering your plain text username or password, enter your secrets using the `{{secrets/<scope-name>/<dcs-secret>}}` format. If you use the API, enter the secrets in the `basic_auth` fields.

For information on creating secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
