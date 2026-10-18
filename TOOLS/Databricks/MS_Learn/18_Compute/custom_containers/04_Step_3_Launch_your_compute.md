---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers/04_Step_3_Launch_your_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for dedicated compute - Step 3: Launch your compute

[← Step 2: Push your base image](<03_Step_2_Push_your_base_image.md>) · [Use an init script →](<05_Use_an_init_script.md>) · section 4/5 of [Databricks Container Services for dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Databricks Container Services runs compute from a custom Docker image for full control over system libraries, a locked-down environment, and Docker CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can launch your compute using the UI or the API.

### Launch your compute using the UI

1. On the [Create compute page](<../configure/_index.md>), specify a Databricks Runtime Version that supports Databricks Container Services.
2. Under **Advanced**, select the **Docker** tab.
3. Select **Use your own Docker container**.
4. In the **Docker Image URL** field, enter your custom Docker image.

   Docker image URL examples:

   | Registry | Tag format |
   | --- | --- |
   | Docker Hub | `<organization>/<repository>:<tag>` (for example: `databricksruntime/standard:latest`) |
   | Azure Container Registry | `<your-registry-name>.azurecr.io/<repository-name>:<tag>` |
5. Select the authentication type. You can use secrets to store username and password authentication values. See [Docker image authentication](#auth).

### Launch your compute using the API

1. [Generate an API token](https://docs.databricks.com/api/workspace/tokenmanagement).
2. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) to launch a compute with your custom Docker base.

   ```bash
   databricks clusters create \
   --cluster-name <cluster-name> \
   --node-type-id Standard_DS3_v2 \
   --json '{
     "num_workers": 0,
     "docker_image": {
       "url": "databricksruntime/standard:latest",
       "basic_auth": {
         "username": "<docker-registry-username>",
         "password": "<docker-registry-password>"
       }
     },
     "spark_version": "16.4.x-scala2.12"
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
