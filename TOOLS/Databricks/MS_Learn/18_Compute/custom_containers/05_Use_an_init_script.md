---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers/05_Use_an_init_script"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for dedicated compute - Use an init script

[← Step 3: Launch your compute](<04_Step_3_Launch_your_compute.md>) · [overview ↑](<_index.md>) · section 5/5 of [Databricks Container Services for dedicated compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Databricks Container Services runs compute from a custom Docker image for full control over system libraries, a locked-down environment, and Docker CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Container Services enable customers to include init scripts in the Docker container. In most cases, you should avoid init scripts and instead make customizations through Docker directly (using the Dockerfile). However, certain tasks must be executed when the container starts, instead of when the container is built. Use an init script for these tasks.

For example, suppose you want to run a security daemon inside a custom container. Install and build the daemon in the Docker image through your image building pipeline. Then, add an init script that starts the daemon. In this example, the init script would include a line like `systemctl start my-daemon`.

In the API, you can specify init scripts as part of the compute spec as follows. For more information, see the [Clusters API](https://docs.databricks.com/api/workspace/clusters).

```json
"init_scripts": [
    {
        "file": {
            "destination": "file:/my/local/file.sh"
        }
    }
]
```

For Databricks Container Services images, you can also store init scripts in cloud storage.

The following steps take place when you launch a compute that uses Databricks Container Services:

1. VMs are acquired from the cloud provider.
2. The custom Docker image is downloaded from your repo.
3. Azure Databricks creates a Docker container from the image.
4. Databricks Runtime code is copied into the Docker container.
5. The init scripts are executed. See [What are init scripts?](<../init_scripts.md>).

Azure Databricks ignores the Docker `CMD` and `ENTRYPOINT` primitives.

## Enable Container Services

A workspace admin can control whether Databricks Container Services is enabled for the workspace.

Workspace admins can toggle enablement of Databricks Container Service using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). In a JSON request body, specify `enableDcs` to `true`, as in the following example:

```bash
databricks workspace-conf set-status \
--json '{"enableDcs": "true"}'
```
