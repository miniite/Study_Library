---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pat/02_Create_personal_access_tokens_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure Databricks personal access tokens (legacy) - Create personal access tokens for service principals

[← Create personal access tokens for workspace users](<01_Create_personal_access_tokens_for.md>) · [Perform personal access token authentication →](<03_Perform_personal_access_token_auth.md>) · section 2/4 of [Authenticate with Azure Databricks personal access tokens (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to set up Azure Databricks authentication by using Azure Databricks personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A service principal can create personal access tokens for itself.

1. Run the following command to generate an access token:

   ```bash
   databricks tokens create \
     --lifetime-seconds <lifetime-seconds> \
     -p <profile-name>
   ```

   Replace the following values:

   - `<lifetime-seconds>`: Token lifetime in seconds, such as 86400 for 1 day. Defaults to the workspace maximum (typically 730 days).
   - `<profile-name>`: Configuration profile with authentication information. Defaults to `DEFAULT`.
2. Copy the `token_value` from the response, which is the access token for your service principal. Save the token securely and don't share it. If you lose it, you must create a new token.

If you can't create or use tokens, your workspace administrator might have disabled tokens or not granted you permission. See your workspace administrator or the following:

- [Enable or disable personal access token authentication for the workspace](<../../26_Security_compliance/tokens/_index.md>)
- [Personal access token permissions](<../../26_Security_compliance/api_access_permissions.md#pat>)
