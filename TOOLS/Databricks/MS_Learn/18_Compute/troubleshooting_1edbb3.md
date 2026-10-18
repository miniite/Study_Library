---
id: "TOOLS/Databricks/MS_Learn/18_Compute/troubleshooting_1edbb3"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/troubleshooting"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Artifact Registry

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/troubleshooting)

<!-- explainer:start -->
> **From Microsoft Learn** - Resolve common Artifact Registry issues with Beta access, Docker authentication, image pushes, discovery, and image acceleration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/troubleshooting](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Databricks Artifact Registry** from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>). Databricks will announce pricing for Artifact Registry when it becomes generally available.

Use this page to resolve common issues with Artifact Registry. For the complete setup and image push workflow, see [Get started with Artifact Registry](<get_started/_index.md>).

## Beta access issues

### Artifact Registry is not enabled

Ask a workspace admin to enable **Databricks Artifact Registry** on the workspace **Previews** page. If the preview is not available, verify that the workspace is in a region that supports Artifact Registry. See [Limitations](<artifact_registry.md#dar-limitations>).

### Preview status is temporarily unavailable

Retry the operation. If the error persists, collect the error details and request ID, if present, when you request help.

## Docker authentication issues

### The Docker authentication command is unavailable

Install or update the Databricks CLI (command-line interface) to the minimum supported version in [Requirements](<get_started/01_Requirements_Set_up_Docker_authent.md#requirements>), then run `databricks auth docker configure` again.

### Docker cannot get registry credentials

Create or refresh a workspace OAuth profile, configure Docker for the workspace registry, and retry the Docker operation. Run the following commands:

```bash
databricks auth login --profile <profile>
databricks auth docker configure --profile <profile>
```

Verify that `<profile>` points to the intended workspace. If you use the default profile, omit `--profile <profile>` from the Docker authentication command.

The Docker credential helper does not support profiles that use personal access tokens, OAuth machine-to-machine (M2M) credentials, or account-only authentication. For the complete authentication steps, see [Set up Docker authentication](<get_started/_index.md>).

### A long-running push returns an authorization error

The Docker credential helper supplies a short-lived workspace OAuth access token. If a long-running push returns an authorization error, retry `docker push` so that the credential helper requests a new token. For the credential lifetime, see [Limitations](<artifact_registry.md#dar-limitations>).

### The registry hostname does not match

Run `databricks auth docker host --profile <profile>` to check the registry hostname and Docker credential helper status for the selected profile. Verify that the profile points to the intended workspace. Retag the image with the correct [registry hostname](<get_started/_index.md>) before you retry a push.

## Image push issues

### The push returns a permission error

Verify that the principal has the privileges required for the push operation. See [Grant permissions](<get_started/_index.md>).

### The image name is rejected

Use the `<registry-hostname>/<catalog>.<schema>.<artifact>:<tag>` format. For the artifact segment requirements, see [Artifact name requirements](<get_started/_index.md>).

### The catalog or schema does not exist

Artifact Registry does not create catalogs or schemas. The target catalog and schema must already exist in Unity Catalog and be accessible from the workspace. Create the missing object or use an existing catalog and schema, then verify the required privileges before you retry the push.

## Image discovery issues

### The image or version does not appear

Confirm that the Docker push completed successfully and that you are listing the same catalog, schema, and artifact name that you pushed. Use the Software Artifacts API rather than the registry endpoint to list artifacts and versions. See [Discover images and versions](<get_started/_index.md>).

### A registry operation is not supported

The registry endpoint does not support this operation. Use the Software Artifacts API to discover images and versions. For the restrictions, see [Limitations](<artifact_registry.md#dar-limitations>).

## Image acceleration issues

### Image acceleration remains `UNSPECIFIED`

`UNSPECIFIED` does not identify a failure. See [Limitations](<artifact_registry.md#dar-limitations>) for image acceleration eligibility, including the image size limit. Larger eligible images take longer to convert. Check the status again later. If an eligible image does not reach `SUCCESS` after multiple hours, [contact Databricks Support](#support). For status definitions, see [Check image acceleration status](<get_started/_index.md>).

## Get help

When you request help, include the following information:

- The cloud, region, workspace URL, and Databricks CLI version.
- The command that failed and its complete error message.
- The registry hostname and the `catalog.schema.artifact:tag` name.
- The image digest, API request ID, and operation timestamp, if available.

Share this information only through a private support channel. Do not post workspace URLs, registry hostnames, artifact names, or complete errors in public forums.

Remove tokens, passwords, and registry credentials from error messages, command output, and other diagnostics before you share them.
