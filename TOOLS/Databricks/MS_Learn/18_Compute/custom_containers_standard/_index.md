---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers_standard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for standard compute

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to customize Azure Databricks standard compute with Docker images using Databricks Container Services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Databricks Container Services for standard compute is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). A workspace admin must [enable this feature](#enable) from the workspace **Previews** page. This is a separate service from [Databricks Container Services for dedicated compute](<../custom_containers/_index.md>), which is generally available.

Databricks Container Services for standard compute lets you specify a Docker image when you create [standard compute](<../standard_overview.md>), giving you access to custom containers in shared compute environments. Your Docker image is the only definition of the workload environment, so you can reproduce the remote environment locally for consistent results across development and production.

Your custom image is used for sandbox containers that run user code, such as Python REPL commands and Python UDFs. The Spark engine runs in a Databricks-managed environment, and Spark queries are sent between the sandbox containers and the Spark engine using [Spark Connect](https://spark.apache.org/spark-connect/).

Additionally, to help build your custom image, Azure Databricks provides base images aligned with [serverless environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) that you can extend to meet your needs.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Build your custom image](<02_Step_2_Build_your_custom_image.md>)
3. [Step 3: Push your image to a registry](<03_Step_3_Push_your_image_to_a_regist.md>)
4. [Step 4: Launch your compute](<04_Step_4_Launch_your_compute.md>)
5. [Use Databricks Container Services with an instance pool](<05_Use_Databricks_Container_Services.md>)
6. [Migrate from the original Databricks Container Services](<06_Migrate_from_the_original_Databric.md>)
