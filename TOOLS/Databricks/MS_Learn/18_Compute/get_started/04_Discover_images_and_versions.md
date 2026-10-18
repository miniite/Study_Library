---
id: "TOOLS/Databricks/MS_Learn/18_Compute/get_started/04_Discover_images_and_versions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Artifact Registry - Discover images and versions

[← Push an image](<03_Push_an_image.md>) · [overview ↑](<_index.md>) · section 4/4 of [Get started with Artifact Registry](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Configure Docker authentication for Artifact Registry, grant access, push images, and check image acceleration status.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the Software Artifacts API to list artifacts in a catalog and schema and then list the versions of an artifact.

Note

Dedicated Databricks CLI commands for listing and managing Artifact Registry images are not available. Use `databricks api` to call the Software Artifacts API.

The following examples use the profile that you configured for Docker authentication. Omit `--profile <profile>` if it is your default Databricks CLI profile.

### List artifacts

To list artifacts, run the following command:

```bash
databricks api get --profile <profile> \
  "/api/2.1/unity-catalog/software-artifacts?parent=schemas/<catalog>.<schema>"
```

The response includes the artifact name and owner. If the response includes `next_page_token`, pass its value in the `page_token` query parameter to retrieve the next page, for example, `&page_token=<next_page_token>`.

### List versions

To list versions for an artifact, run the following command:

```bash
databricks api get --profile <profile> \
  "/api/2.1/unity-catalog/software-artifacts/<catalog>.<schema>.<artifact>/versions"
```

The response includes the image digest, tags, and `image_acceleration_details.status` for each version. For response limits, see [Limitations](<../artifact_registry.md#dar-limitations>).

## Check image acceleration status

Read `image_acceleration_details.status` from the artifact version response:

| Status | Meaning |
| --- | --- |
| `SUCCESS` | Image acceleration completed successfully. |
| `UNSPECIFIED` | No successful image acceleration result has been recorded. This status does not identify a failure. |

## Use images in supported Azure Databricks workloads

After you push an image to Artifact Registry, reference it when you create a supported Azure Databricks workload.

To use an image in an AI Runtime workload, see [Use custom Docker images with AI Runtime](<../../15_Machine_learning/docker_images/_index.md>).

## Additional resources

- [Troubleshoot Artifact Registry](<../troubleshooting_1edbb3.md>)
- [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>)
- [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>)
- [`auth` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/auth-commands)
- [Azure Databricks REST API](<../../23_Developers/rest_api/_index.md>)
