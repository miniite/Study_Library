---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/07_Policies_Context_attribute_functio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Policies - Context attribute functions (Beta)

[← Policies - Identity attribute functions (Beta)](<06_Policies_Identity_attribute_functi.md>) · [Policies - User-defined functions (UDFs) →](<08_Policies_User_defined_functions_UD.md>) · section 7/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Context attributes in ABAC policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use them, an account admin must enable the **UC ABAC Context Attributes** preview from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

Context attributes are used to restrict data access for requests made on a user's behalf through an OAuth application. This setup can be used to restrict agents from accessing data when they act on behalf of a user, while keeping that same data accessible if the user queries it directly in the workspace.

It covers any OAuth application, whether a built-in app like the Azure Databricks CLI or a [custom OAuth app](<../../12_Unity_Gateway/authentication_networking.md#connect-oauth>). There are two different context attributes:

- `request.is_on_behalf_of`: the string `'true'` or `'false'`. Indicates if the request is executed on behalf of a user through an OAuth app. Any request from an OAuth app has this value set to `'true'`.
- `request.client_id`: the OAuth client ID. This can be used to target a specific OAuth client, either a built-in OAuth app (for example, `databricks-cli`) or a custom OAuth app. The `client_id` can be observed under **Settings** > **App Connections** in the account console. For Databricks Apps, it can also be observed on the app's **Authorization** details page, under **OAuth2 App Client ID**. Or, it can be queried from the `identity_metadata.acting_resource` field in the [audit logs](<../../25_Administration/audit_logs.md>).

These attributes are not user-modifiable and are explicitly provided by the system. A caller influences them only by how they authenticate. These attributes can be used to identify external agents, not for Genie.

Context attributes can be used through the following functions:

| Function | Context | Description |
| --- | --- | --- |
| `has_context_attribute('key')` | Column mask & Row filter (`WHEN`) | Returns `true` if the context has the specified attribute. |
| `has_context_attribute_value('key', 'attribute_value')` | Column mask & Row filter (`WHEN`) | Returns `true` if the context has the specified attribute value. |

Attribute keys are case-insensitive, and values are case-sensitive.

To learn how to use these context attributes to control access from external agents, see [Restrict access for external agents acting on behalf of a user](<../common_patterns/_index.md>).
