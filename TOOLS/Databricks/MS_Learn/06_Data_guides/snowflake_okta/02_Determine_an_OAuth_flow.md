---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_okta/02_Determine_an_OAuth_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (Okta) - Determine an OAuth flow

[← Requirements](<01_Requirements.md>) · [Configure Okta →](<03_Configure_Okta.md>) · section 2/6 of [Run federated queries on Snowflake (Okta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to run federated queries on Snowflake data not managed by Azure Databricks using Okta as the external OAuth provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To choose the correct OAuth flow for your Snowflake connector, you need to understand the two primary types: U2M (User-to-Machine) and M2M (Machine-to-Machine).

U2M is an authorization flow where the application (Azure Databricks) receives permission to act on behalf of the user. This flow is interactive, meaning the user is prompted to sign in when creating a foreign connection, and the application receives an **access token scoped to the user's permissions**.

M2M is a non-interactive flow used when an application needs to access resources directly without user involvement. In this flow, the application must be registered in the OAuth provider with a set of permissions, independent of any specific user.

In a Azure Databricks workspace, **OAuth** refers to U2M authentication, and **OAuth Machine to Machine** refers to M2M authentication.
