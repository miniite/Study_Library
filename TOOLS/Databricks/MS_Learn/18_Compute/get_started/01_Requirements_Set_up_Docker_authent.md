---
id: "TOOLS/Databricks/MS_Learn/18_Compute/get_started/01_Requirements_Set_up_Docker_authent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Artifact Registry - Requirements + Set up Docker authentication

[← overview](<_index.md>) · [Grant permissions →](<02_Grant_permissions.md>) · section 1/4 of [Get started with Artifact Registry](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Configure Docker authentication for Artifact Registry, grant access, push images, and check image acceleration status.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started](https://learn.microsoft.com/en-us/azure/databricks/artifact-registry/get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

Before you begin, you must have:

- A workspace in a region that supports Artifact Registry. See [Limitations](<../artifact_registry.md#dar-limitations>).
- The [Databricks CLI (command-line interface)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) version 1.18.0 or above installed on your local machine.
- The Docker CLI installed on your local machine.
- An existing Unity Catalog catalog and schema that are accessible from the workspace.
- The Unity Catalog privileges for your operation.

The Databricks CLI includes an experimental command that configures Docker to request credentials for the workspace registry. The Docker credential helper requires a workspace OAuth profile created by `databricks auth login`. It does not support profiles that use personal access tokens, OAuth machine-to-machine (M2M) credentials, or account-only authentication.

1. Create or refresh a profile for the target workspace:

   ```bash
   databricks auth login --profile <profile>
   ```
2. Configure Docker authentication for the workspace registry:

   ```bash
   databricks auth docker configure --profile <profile>
   ```

   Omit `--profile <profile>` to use your default Databricks CLI profile.

   The Databricks CLI infers the registry region and prints the workspace registry hostname. Use this hostname when you [push an image](#push-an-image).
