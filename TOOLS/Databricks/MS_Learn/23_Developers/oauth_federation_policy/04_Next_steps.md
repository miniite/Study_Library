---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_policy/04_Next_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a federation policy - Next steps

[← Account-wide token federation](<03_Account_wide_token_federation.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure a federation policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create and configure an OAuth token federation policy for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you configure a federation policy for your account:

- Configure your identity provider (IdP) to generate tokens that your users can exchange with Azure Databricks. Refer to your IdP’s documentation for setup details. For instructions to enable workload identity federation with common IdPs, see [Enable workload identity federation in CI/CD](<../oauth_federation_provider.md>).
- Use a JWT from your IdP to access the Azure Databricks API by first exchanging it for a Azure Databricks OAuth token. Include the Azure Databricks OAuth token in the `Bearer:` header of your API call to complete the request. The JWT must be valid and signed using the RS256 or ES256 algorithms. For implementation details, see [Authenticate with an identity provider token](<../oauth_federation_exchange/_index.md>).
