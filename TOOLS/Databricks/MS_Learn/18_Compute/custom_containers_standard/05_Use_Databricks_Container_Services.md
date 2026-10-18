---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers_standard/05_Use_Databricks_Container_Services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for standard compute - Use Databricks Container Services with an instance pool

[← Step 4: Launch your compute](<04_Step_4_Launch_your_compute.md>) · [Migrate from the original Databricks Container Services →](<06_Migrate_from_the_original_Databric.md>) · section 5/6 of [Databricks Container Services for standard compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to customize Azure Databricks standard compute with Docker images using Databricks Container Services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Databricks Container Services with an instance pool, you must create the pool using the [Instance Pools API](https://docs.databricks.com/api/workspace/instancepools), not the UI.

The pool must be created with Docker images preloaded. This warms idle instances with your custom image so workloads start faster. Set the `preloaded_docker_images` field on the request with the same image references and authentication you use when launching compute directly. The field is a list, so a single pool can preload multiple images.

The pool and its attached compute resources must agree on whether Docker is in use. If a pool does not have `preloaded_docker_images` set, you cannot launch Databricks Container Services compute against it. Create a new pool with `preloaded_docker_images` set.

For pools created with `preloaded_docker_images`, any compute resource launched against the pool must supply a matching `docker_image` in its create request. Otherwise, compute creation fails with `'docker_image' must be provided for cluster created with instance pool: <pool-id>`.
