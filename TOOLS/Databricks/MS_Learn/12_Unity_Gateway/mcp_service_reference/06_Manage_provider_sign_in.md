---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/06_Manage_provider_sign_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Manage provider sign-in

[← Grant access](<05_Grant_access.md>) · [Update an MCP →](<07_Update_an_MCP.md>) · section 6/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For MCPs that use per-user OAuth, each caller signs in to the external provider. For interactive sign-in, follow [External services setup](<../built_in_mcp_services/_index.md>).

The credential APIs are in Beta. To integrate them into your own OAuth flow:

1. [Create the caller's credential](https://docs.databricks.com/api/ai-gateway/v1/create-mcp-service-user-mapped-credential) with the OAuth exchange fields: `authorization_code`, `pkce_verifier`, and `oauth_redirect_uri`.
2. [Check the credential status](https://docs.databricks.com/api/ai-gateway/v1/get-mcp-service-user-mapped-credential). `provisioning_info.state` must be `ACTIVE` before the credential is usable. `NOT_FOUND` means the caller has no credential yet.
3. To sign out, [delete the caller's credential](https://docs.databricks.com/api/ai-gateway/v1/delete-mcp-service-user-mapped-credential).

These operations manage the calling user's credential. The caller needs [access to the MCP](<../govern_mcp_service/_index.md>).
