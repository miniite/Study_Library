---
id: "TOOLS/Databricks/MS_Learn/18_Compute/get_started/03_Push_an_image"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Artifact Registry - Push an image

[← Grant permissions](<02_Grant_permissions.md>) · [Discover images and versions →](<04_Discover_images_and_versions.md>) · section 3/4 of [Get started with Artifact Registry](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Configure Docker authentication for Artifact Registry, grant access, push images, and check image acceleration status.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the workspace registry hostname with the image's `catalog.schema.artifact:tag` name.

### Get the registry hostname

Use the registry hostname printed by `databricks auth docker configure`. To find the hostname for a profile later and check whether its Docker credential helper is configured, run:

```bash
databricks auth docker host --profile <profile>
```

If you need to construct the hostname manually, use the numeric workspace ID and workspace region. To find the workspace ID, see [Workspace instance names, URLs, and IDs](<../../05_Workspace_UI/workspace_details.md#workspace-url>).

To find the workspace region, open the [workspace switcher](<../../05_Workspace_UI/navigate_workspace.md#workspace-switcher>) in the top navigation bar. The region appears below the workspace name. You can also find it in the [account console](https://accounts.azuredatabricks.net) under **Workspaces**.

Use the following hostname:

```text
<workspace-id>.container.<region>.azuredatabricks.net
```

### Artifact name requirements

Important

Artifact names must be fully qualified Unity Catalog names in the format `<catalog>.<schema>.<artifact>`. Do not use slashes within the name. See [The Unity Catalog object hierarchy](<../../27_Unity_Catalog/securable_objects/_index.md>).

The `<artifact>` segment can contain up to 255 characters. Use only lowercase letters, numbers, underscores, and hyphens. It must start and end with a letter or number. Use no more than two consecutive underscores, and do not place an underscore next to a hyphen.

### Tag and push the image

Warning

Do not include credentials or other sensitive data in an image. Check the image before you push it. Artifact versions are immutable, and delete requests are not supported. If you push sensitive data, rotate or revoke it immediately and ask an administrator to restrict any `READ VOLUME` grants that apply to the affected artifact. Stop using the affected digest and every tag that resolves to it, then see the [information to include when you request help](<../troubleshooting_1edbb3.md#support>).

1. Tag a local image for Artifact Registry:

   ```bash
   docker tag <local-image>:<local-tag> \
     <registry-hostname>/<catalog>.<schema>.<artifact>:<tag>
   ```
2. Push the image:

   ```bash
   docker push <registry-hostname>/<catalog>.<schema>.<artifact>:<tag>
   ```
