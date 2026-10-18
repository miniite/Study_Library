---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for dedicated compute

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks Container Services runs compute from a custom Docker image for full control over system libraries, a locked-down environment, and Docker CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

A Beta version of Databricks Container Services for **standard** access mode compute is also available. See [Databricks Container Services for standard compute](<../custom_containers_standard/_index.md>).

Databricks Container Services lets you specify a Docker image when you create compute. Some example use cases include:

- Library customization: you have full control over the system libraries you want installed.
- Golden container environment: your Docker image is a locked down environment that will never change.
- Docker CI/CD integration: you can integrate Azure Databricks with your Docker CI/CD pipelines.

You can also use Docker images to create custom deep learning environments on compute with GPU devices. For additional information about using GPU compute with Databricks Container Services, see [Databricks Container Services on GPU compute](<../gpu/_index.md>).

For tasks to be executed each time the container starts, use an [init script](#containers-init-script).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Build your base](<02_Step_1_Build_your_base.md>)
3. [Step 2: Push your base image](<03_Step_2_Push_your_base_image.md>)
4. [Step 3: Launch your compute](<04_Step_3_Launch_your_compute.md>)
5. [Use an init script](<05_Use_an_init_script.md>)
