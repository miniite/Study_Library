---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_dd69d9"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure authentication settings such as OAuth and PAT for the Databricks JDBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Databricks JDBC Driver](<../jdbc_oss.md>) supports multiple authentication methods depending on your use case. This page describes how to configure each method and lists the required connection properties.

To configure authentication for the Databricks JDBC Driver, use one of the following methods:

- [OAuth 2.0 token pass-through](#token-passthrough) (including [token federation](#token-federation) with external identity providers)
- [OAuth user-to-machine (U2M) authentication](#u2m)
- [OAuth machine-to-machine (M2M) authentication](#m2m)
- [Databricks personal access token](#pat)

## Sections (read in order)

1. [OAuth 2.0 token pass-through](<01_OAuth_2_0_token_pass_through.md>)
2. [OAuth user-to-machine (U2M) authentication](<02_OAuth_user_to_machine_U2M_authenti.md>)
3. [OAuth machine-to-machine (M2M) authentication](<03_OAuth_machine_to_machine_M2M_authe.md>)
4. [Databricks personal access token](<04_Databricks_personal_access_token.md>)
