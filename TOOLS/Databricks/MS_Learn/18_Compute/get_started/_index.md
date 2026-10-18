---
id: "TOOLS/Databricks/MS_Learn/18_Compute/get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Artifact Registry

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Docker authentication for Artifact Registry, grant access, push images, and check image acceleration status.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Databricks Artifact Registry** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>). Databricks will announce pricing for Artifact Registry when it becomes generally available.

Use Artifact Registry to push container images with Docker and govern them in Unity Catalog.

This page shows you how to configure authentication, grant access, push an image, and discover it. For concepts and limitations, see [Artifact Registry](<../artifact_registry.md>). If a command or operation fails, see [Troubleshoot Artifact Registry](<../troubleshooting_1edbb3.md>).

## Sections (read in order)

1. [Requirements + Set up Docker authentication](<01_Requirements_Set_up_Docker_authent.md>)
2. [Grant permissions](<02_Grant_permissions.md>)
3. [Push an image](<03_Push_an_image.md>)
4. [Discover images and versions](<04_Discover_images_and_versions.md>)
