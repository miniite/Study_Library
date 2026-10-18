---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_fdbf89"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks ODBC Driver

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks authentication settings for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure Azure Databricks authentication settings for the [Databricks ODBC Driver](<../odbc.md>).

The Databricks ODBC Driver supports the following Azure Databricks authentication types:

- [Microsoft Entra ID token](#authentication-ms-entra-id)
- [OAuth 2.0 tokens](#authentication-pass-through)
- [Databricks OAuth user-to-machine (U2M) authentication](#authentication-u2m)
- [Microsoft Entra ID OAuth user-to-machine (U2M) authentication](#authentication-u2m-azure)
- [OAuth machine-to-machine (M2M) authentication](#authentication-m2m)
- [Microsoft Entra ID OAuth machine-to-machine (M2M) authentication](#authentication-m2m-azure)
- [Azure managed identities authentication](#authentication-azure-mi)
- [Azure Databricks personal access token (legacy)](#authentication-pat)

## Sections (read in order)

1. [Microsoft Entra ID token](<01_Microsoft_Entra_ID_token.md>)
2. [OAuth 2.0 tokens](<02_OAuth_2_0_tokens.md>)
3. [Databricks OAuth user-to-machine (U2M) authentication](<03_Databricks_OAuth_user_to_machine_U.md>)
4. [Microsoft Entra ID OAuth user-to-machine (U2M) authentication](<04_Microsoft_Entra_ID_OAuth_user_to_m.md>)
5. [OAuth machine-to-machine (M2M) authentication](<05_OAuth_machine_to_machine_M2M_authe.md>)
6. [Microsoft Entra ID OAuth machine-to-machine (M2M) authentication](<06_Microsoft_Entra_ID_OAuth_machine_t.md>)
7. [Azure managed identities authentication](<07_Azure_managed_identities_authentic.md>)
8. [Azure Databricks personal access token (legacy)](<08_Azure_Databricks_personal_access_t.md>)
