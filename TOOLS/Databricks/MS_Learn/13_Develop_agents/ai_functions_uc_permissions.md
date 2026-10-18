---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_functions_uc_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-uc-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Functions Unity Catalog permissions

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-uc-permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use AI Functions UC permissions to control which task-specific AI Functions your organization can access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-uc-permissions](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-uc-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

AI Functions Unity Catalog permissions is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) but requires enablement. Reach out to your Databricks account team to enable this feature. After enablement, see  [Manage account-level previews](<../25_Administration/manage_previews.md#account>) for how account admins can control access to this feature.

Metastore admins use AI Functions Unity Catalog permissions to centrally control access to all task-specific AI Functions in the `system.ai` schema, for example, to govern access based on compliance or data-handling requirements. Admins can block specific AI Functions account-wide or grant access to specific groups or users.

## How AI Functions Unity Catalog permissions work

AI Functions Unity Catalog permissions use Unity Catalog permissions on the `system.ai` schema and individual AI Function objects. By default, all users have `EXECUTE` permission on the `system.ai` schema, which opens all supported AI Functions to users.

To restrict which AI Functions are open to users, admins remove the default `EXECUTE` permission from the schema and then selectively grant it on approved individual functions. The AI Functions service automatically enforces permissions on every request.

## Requirements

- Compute running Databricks Runtime 17.3 LTS or above.
- Unity Catalog must be enabled for your account.
- [Metastore admin](<../27_Unity_Catalog/admin_privileges/_index.md>) or Unity Catalog admin privileges.
- The feature must be enabled for your account. Reach out to your Databricks account team to enable it.

## Step 1: Remove EXECUTE permission from the schema

Removing `EXECUTE` from the `system.ai` schema clears all default access to AI Functions. No user can invoke any AI Function until permissions are explicitly re-granted.

1. Go to **Catalog**. Select the **system** catalog, then the **ai** schema. Click the **Permissions** tab.
2. Revoke `EXECUTE` from **All Users** (or from all groups).

Important

After you remove `EXECUTE` from the schema, calls to all AI Functions stop immediately.

## Step 2: Grant `EXECUTE` on approved AI Functions

For each AI Function your organization approves, selectively grant `EXECUTE` privilege.

1. In Catalog Explorer, under the **system** catalog, select **ai** > **functions**, then your target function.
2. Click the **Permissions** tab.
3. Grant `EXECUTE` to **All Users**, or to specific groups.

Repeat for each approved AI Function. This creates an allow-list of permitted AI Functions.

## Limitations

- AI Functions Unity Catalog permissions only apply to AI Functions under the `system.ai` schema.
- AI Functions Unity Catalog permissions do not govern `ai_query`. Because `ai_query` calls a model serving endpoint directly, govern access to it with [foundation model Unity Catalog permissions](<../12_Unity_Gateway/model_uc_permissions.md>) instead.

## Additional resources

- [Transform unstructured data using AI Functions](<ai_functions/_index.md>)
- [Foundation model Unity Catalog permissions](<../12_Unity_Gateway/model_uc_permissions.md>)
