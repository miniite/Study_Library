---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers_standard/06_Migrate_from_the_original_Databric"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for standard compute - Migrate from the original Databricks Container Services

[← Use Databricks Container Services with an instance pool](<05_Use_Databricks_Container_Services.md>) · [overview ↑](<_index.md>) · section 6/6 of [Databricks Container Services for standard compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to customize Azure Databricks standard compute with Docker images using Databricks Container Services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Container Services for standard compute is a different service from the original [Databricks Container Services for dedicated compute](<../custom_containers/_index.md>). This feature has the following differences:

- Workloads execute through the [Spark Connect](https://spark.apache.org/spark-connect/) protocol.
- Init scripts do not modify your workload's Python environment. You must install all Python dependencies in the Docker image. You can continue using init scripts for applications that consume data from Spark, such as Datadog or Kafka agents.

To migrate from the original Databricks Container Services for dedicated compute, rebuild your custom image on the Databricks Container Services for standard compute and update your compute configuration:

1. Replace the `FROM` line in your Dockerfile with a base image whose [minimum Databricks Runtime requirement](#requirements) is met by your target runtime. For AWS Graviton, use the corresponding `-arm` image variant.
2. Port your Dockerfile instructions to the new base image. Standard Dockerfile instructions are supported, with the exceptions listed in [Step 2: Build your custom image](#step-2-build-your-custom-image).
3. Install Python packages into `/databricks/python3` instead of any other virtualenv. Workloads (notebooks, Python wheel jobs, Python script jobs) read from this path.
4. Update your compute configuration to use **Standard** access mode and select a Databricks Runtime version that meets the [minimum requirement for your base image](#requirements).
5. Move any Python environment setup that an init script previously performed into the Dockerfile.

## Limitations

In addition to the standard compute [limitations](<../standard_limitations/_index.md>), Databricks Container Services for standard compute has the following limitations:

- Compute-scoped libraries are not supported.
- Private package repositories are not supported.
- Databricks Runtime for Machine Learning is not supported.
- To launch standard compute with Databricks Container Services against an [instance pool](<../pools.md>), the pool must be created with `preloaded_docker_images` set. See [Use Databricks Container Services with an instance pool](#pools).

## Troubleshooting

If the **Docker** tab does not appear under **Advanced** when you create compute, Databricks Container Services is not enabled for your workspace. A workspace admin must enable it in the workspace before any user can specify a Docker image. See [Enable Container Services](<../custom_containers/05_Use_an_init_script.md#enable-container-services>).

The **Docker** tab can also be hidden by a compute policy that hides the `docker_image.url` attribute. If the feature is enabled but the tab is still missing, ask a workspace admin to check whether the policy assigned to you hides this attribute. See [Supported attributes](<../../25_Administration/policy_definition/_index.md>).
