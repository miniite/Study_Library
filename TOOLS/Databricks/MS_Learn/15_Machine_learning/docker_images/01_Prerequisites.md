---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/docker_images/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom Docker images with AI Runtime - Prerequisites

[← overview](<_index.md>) · [Use a Docker image in a workload →](<02_Use_a_Docker_image_in_a_workload.md>) · section 1/5 of [Use custom Docker images with AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Push a custom Docker image to Artifact Registry and use its Unity Catalog name in an AI Runtime workload submitted with the Databricks CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Install or update to Databricks CLI version 1.19.0 or above. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- Ask a workspace admin to enable the **AI Runtime Beta Features** preview. For instructions, see  [Manage workspace-level previews](<../../25_Administration/manage_previews.md#workspace>).
- Set up Artifact Registry in the same workspace and obtain permission to push and read images. See [Get started with Artifact Registry](<../../18_Compute/get_started/_index.md>).
- Install and start Docker on your local machine.

## Push an image to Artifact Registry

Before using a custom image with AI Runtime, store it in Artifact Registry in the same workspace that you use to submit the workload.

1. Create or select a Unity Catalog catalog and schema for the image.
2. Follow [Get started with Artifact Registry](<../../18_Compute/get_started/_index.md>) to configure Docker authentication, grant the required privileges, and push the image.
3. Note the image's Unity Catalog name in the following format:

   ```text
   <catalog>.<schema>.<image>:<tag>
   ```

   For example, `main.ml.training:v1`. Do not include the registry hostname in the workload configuration.

Tip

Alternatively, use the [`databricks air images push` helper command](<../image_push.md>) in Databricks CLI.
