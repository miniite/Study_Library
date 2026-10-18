---
id: "TOOLS/Databricks/MS_Learn/18_Compute/custom_containers_standard/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Container Services for standard compute - Requirements

[← overview](<_index.md>) · [Step 2: Build your custom image →](<02_Step_2_Build_your_custom_image.md>) · section 1/6 of [Databricks Container Services for standard compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to customize Azure Databricks standard compute with Docker images using Databricks Container Services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard](https://learn.microsoft.com/en-us/azure/databricks/compute/custom-containers-standard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Databricks Container Services for standard compute:

- The compute resource must be running Databricks Runtime 18 LTS or above and use the **Standard** access mode.
- You must have a recent Docker daemon with the `docker` command available on your `PATH`.

Note

Be sure to select **18 LTS**. Do not select **18.0**, **18.1**, or **18.2**.

Use the following table to identify the minimum Databricks Runtime version required by each base image:

| Base image | Minimum Databricks Runtime | Minimum API `spark_version` | Serverless environment version |
| --- | --- | --- | --- |
| `databricksruntime/environment:v6-standard` | 19 | `19.x-scala2.13` | [6](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/six) |
| `databricksruntime/environment:v5-standard` | 18 LTS | `18.3.x-scala2.13` | [5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five) |

## Step 1: Enable Databricks Container Services for standard compute

To use Databricks Container Services for standard compute, a workspace admin must enable the feature from the **Previews** page:

1. Sign in to your Azure Databricks workspace as an administrator.
2. From the user menu in the upper right, click **Previews**.
3. Find **DCS for standard compute** and turn it on.
