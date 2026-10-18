---
id: "TOOLS/Databricks/MS_Learn/18_Compute/artifact_registry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Artifact Registry

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/)

<!-- explainer:start -->
> **From Microsoft Learn** - Store and govern container images in Artifact Registry, discover image versions, and check image acceleration status.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Databricks Artifact Registry** from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>). Databricks will announce pricing for Artifact Registry when it becomes generally available.

Artifact Registry stores container images as governed assets in Unity Catalog. The images are stored in the same region as the Unity Catalog metastore. Use it to push images with standard Docker commands, control access with Unity Catalog privileges, and make images available to supported Azure Databricks workloads.

## Key concepts

- **Artifact:** A named container image stored in Unity Catalog, identified by a three-level name in the format `catalog.schema.artifact`.
- **Tag:** A mutable alias that points to an artifact version using the format `catalog.schema.artifact:tag`. Pushing a tag again can change the version that the tag resolves to. For repeatable deployments, avoid mutable tags such as `latest` and reference a digest when the workload accepts digest references.
- **Image digest:** An immutable, content-addressed identifier for a specific version of an artifact.
- **Image acceleration:** An optimization that Azure Databricks applies automatically after you push an eligible image to Artifact Registry. This process converts the image to a format designed to reduce pull latency for supported workloads. To check an artifact version's image acceleration status, see [Check image acceleration status](<get_started/_index.md>).

## How Artifact Registry works

Publishers and users work with container images in Artifact Registry through the following lifecycle:

1. **Build and push:** A publisher builds an image, tags it with a three-level Unity Catalog name in the format `catalog.schema.artifact:tag`, and pushes it to the workspace registry. See [Artifact name requirements](<get_started/_index.md>) and [Push an image](<get_started/03_Push_an_image.md#push-an-image>).
2. **Govern:** Artifact Registry stores the image under the specified Unity Catalog catalog and schema. Unity Catalog privileges control who can publish, discover, and read the image. See [Grant permissions](<get_started/_index.md>).
3. **Discover:** Users call the Software Artifacts API to discover available images and versions and to check image acceleration status. See [Discover images and versions](<get_started/_index.md>).
4. **Use:** Users reference an image when they create supported Azure Databricks workloads, such as jobs that run custom container images. See [Use images in supported Azure Databricks workloads](<get_started/_index.md>).

![Diagram of a publisher pushing an image to Artifact Registry, where Unity Catalog governs it before a user discovers and uses it.](<../_media/artifact_registry_lifecycle_358edd_8a3e81.svg>)

## Limitations

The following limitations apply:

**Availability**

- Your workspace and its Unity Catalog metastore must be in the same region. If the regions differ, you cannot use Artifact Registry from that workspace.
- Artifact Registry is available in the following regions:

  - `australiaeast`
  - `brazilsouth`
  - `canadacentral`
  - `centralindia`
  - `centralus`
  - `eastasia`
  - `eastus`
  - `eastus2`
  - `francecentral`
  - `germanywestcentral`
  - `japaneast`
  - `koreacentral`
  - `northcentralus`
  - `northeurope`
  - `southeastasia`
  - `swedencentral`
  - `switzerlandnorth`
  - `uaenorth`
  - `ukwest`
  - `westcentralus`
  - `westeurope`
  - `westus`
  - `westus3`

**Supported use**

- You can use images in Artifact Registry only with supported Azure Databricks workloads. See [Use images in supported Azure Databricks workloads](<get_started/_index.md>).
- You cannot use Docker or another registry client to pull these images or download image blobs directly.

**Authentication**

- The workspace OAuth access token used for Docker authentication expires after one hour. A push that takes longer can fail authorization for a layer uploaded after expiration. Retry the push so that the Docker credential helper requests a new token.

**Image acceleration**

- Images larger than 30 GB cannot be converted for image acceleration.
- Image acceleration does not expose a failed conversion state. See [Check image acceleration status](<get_started/_index.md>).

**Discovery and management**

- Catalog Explorer does not provide an interface for images.
- The registry endpoint does not support Open Container Initiative (OCI) tag-list requests or delete requests.
- The Software Artifacts API returns at most 10 tags for a version when more than 10 tags point to the same digest.

**Artifact names**

- Artifact names have character and formatting restrictions. See [Artifact name requirements](<get_started/_index.md>).

## Additional resources

- To configure authentication, grant access, push an image, and discover its versions, see [Get started with Artifact Registry](<get_started/_index.md>).
- To resolve common Beta access, authentication, push, discovery, and image acceleration issues, see [Troubleshoot Artifact Registry](<troubleshooting_1edbb3.md>).
