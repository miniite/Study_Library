---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_0641b1"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver (Simba)

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks authentication settings for the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page applies to the Simba JDBC Driver (Legacy), versions below version 3. Databricks strongly recommends migrating to the [Databricks JDBC Driver](<../jdbc_oss.md>) for JDBC connectivity. It includes improvements such as support for Unity Catalog metric views, transactions that span multiple SQL statements, stored procedures, faster large-result retrieval, and built-in client telemetry.

This page describes how to configure Azure Databricks authentication settings for the [Databricks JDBC Driver](<../jdbc.md>).

The Databricks JDBC Driver supports the following Azure Databricks authentication types:

- [Microsoft Entra ID token](#authentication-ms-entra-id)
- [OAuth 2.0 tokens](#authentication-pass-through)
- [OAuth user-to-machine (U2M) authentication](#authentication-u2m)
- [Microsoft Entra ID OAuth user-to-machine (U2M) authentication](#authentication-u2m-azure)
- [OAuth machine-to-machine (M2M) authentication](#authentication-m2m)
- [Microsoft Entra ID OAuth machine-to-machine (M2M) authentication](#authentication-m2m-azure)

## Sections (read in order)

1. [Microsoft Entra ID token](<01_Microsoft_Entra_ID_token.md>)
2. [OAuth 2.0 tokens](<02_OAuth_2_0_tokens.md>)
3. [OAuth user-to-machine (U2M) authentication](<03_OAuth_user_to_machine_U2M_authenti.md>)
4. [Microsoft Entra ID OAuth user-to-machine (U2M) authentication](<04_Microsoft_Entra_ID_OAuth_user_to_m.md>)
5. [OAuth machine-to-machine (M2M) authentication](<05_OAuth_machine_to_machine_M2M_authe.md>)
6. [Microsoft Entra ID OAuth machine-to-machine (M2M) authentication](<06_Microsoft_Entra_ID_OAuth_machine_t.md>)
