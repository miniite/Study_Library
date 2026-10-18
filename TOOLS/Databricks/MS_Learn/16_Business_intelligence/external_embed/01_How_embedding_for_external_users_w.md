---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/external_embed/01_How_embedding_for_external_users_w"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is embedding for external users? - How embedding for external users works

[← overview](<_index.md>) · [Ask Genie is not available in external embedding →](<02_Ask_Genie_is_not_available_in_exte.md>) · section 1/10 of [What is embedding for external users?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to implement embedding for external users to control access and manage permissions for embedded dashboards from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/external-embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The diagram and numbered steps that follow explain how users are authenticated and dashboards are populated with user-scoped results when you embed a dashboard for external users.

![A flow chart showing the necessary token exchanges across your application and the Databricks workspace.](<../../_media/external_embed_dcae17_7dff40.png>)

1. **User authentication and request:** The user signs in to your application. Your application's frontend sends an authenticated request to your server for a dashboard access token.
2. **Service principal authentication:** Your server uses the service principal secret to request and receive an OAuth token from the Databricks server. This is a broadly scoped token that can call all dashboard APIs that Azure Databricks has access to on behalf of the service principal. Your server calls the `/tokeninfo` endpoint using this token, passing in basic user information, such as `external_viewer_id` and `external_value`. See  [Securely present dashboards to individual users](#user-values).
3. **User-scoped token generation:** Using the response from the `/tokeninfo` endpoint and the Databricks OpenID Connect (OIDC) endpoint, your server generates a new tightly-scoped token that encodes the user information you have passed in.
4. **Dashboard rendering and data filtering:** The application page instantiates `DatabricksDashboard` from `@databricks/aibi-client` and passes the user-scoped token during construction. The dashboard renders with the user's context. This token authorizes access, supports auditing with `external_viewer_id`, and carries `external_value` for data filtering. Queries in dashboard datasets can reference `__aibi_external_value` to apply per-user filters, ensuring each viewer only sees data they are allowed to view.
