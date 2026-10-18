---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/external_apps_connect/01_How_it_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect external app to Lakebase using SDK - How it works

[← overview](<_index.md>) · [2. Create Postgres role for the service principal →](<02_2_Create_Postgres_role_for_the_ser.md>) · section 1/4 of [Connect external app to Lakebase using SDK](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Connect external applications to Lakebase using the Databricks SDK with OAuth token rotation (Python, Java, Go)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/external-apps-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SDK simplifies OAuth authentication by handling workspace token management automatically:



Your application calls `generate_database_credential()` with the endpoint parameter. The SDK obtains the workspace OAuth token internally (no code needed), requests the database credential from the Lakebase API, and returns it to your application. You then use this credential as the password when connecting to Postgres.

Both the workspace OAuth token and database credential expire after 60 minutes. Connection pools handle automatic refresh by calling `generate_database_credential()` when creating new connections.

## 1. Create service principal with OAuth secret

Create a Azure Databricks service principal with an OAuth secret. Full details are in [Authorize service principal access](<../../23_Developers/oauth_m2m/_index.md>). For building an external app, keep in mind:

- **Set your secret to your preferred lifetime, up to 730-days.** This defines how often you need to refresh the secret, which is used to generate database credentials via rotation.
- **Enable "Workspace access"** for the service principal (Settings → Identity and access → Service principals → `{name}` → Configurations tab). It is required for generating new database credentials.
- **Note the client ID** (a UUID). You use it when creating the matching Postgres role in your app setup and for `PGUSER`.
