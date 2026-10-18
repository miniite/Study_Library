---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/docker_images"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom Docker images with AI Runtime

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images)

<!-- explainer:start -->
> **From Microsoft Learn** - Push a custom Docker image to Artifact Registry and use its Unity Catalog name in an AI Runtime workload submitted with the Databricks CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/docker-images); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must enable the **AI Runtime Beta Features** and **Databricks Artifact Registry** previews from the workspace [Previews page](<../../25_Administration/manage_previews.md#workspace>).

AI Runtime can run a custom Docker container image stored in Artifact Registry. Use a custom image when you need:

- System libraries or complex dependencies that you cannot install with `environment.dependencies`.
- A reproducible environment across development, research, and production.
- Private, organization-approved images built by your platform or security team.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Use a Docker image in a workload](<02_Use_a_Docker_image_in_a_workload.md>)
3. [Examples](<03_Examples.md>)
4. [Build your own image](<04_Build_your_own_image.md>)
5. [Troubleshooting](<05_Troubleshooting.md>)
