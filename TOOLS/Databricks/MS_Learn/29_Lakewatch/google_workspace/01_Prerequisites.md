---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/google_workspace/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Google Workspace audit activity - Prerequisites

[← overview](<_index.md>) · [Configure Google Workspace for ingestion →](<02_Configure_Google_Workspace_for_ing.md>) · section 1/3 of [Google Workspace audit activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Lakewatch provides an API connector to ingest audit activity from Google Workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The connector requires:

1. Serverless [Lakeflow Spark Declarative Pipelines](https://docs.databricks.com/en/dlt/index.html) turned on in your workspace.
2. Unity Catalog, with privileges to create or use a Unity Catalog connection. See [Connection permissions](<../api_connectors.md#connection-permissions>).
3. A Google Workspace administrator account with the **Reports** privilege. Super administrators already have this privilege. Otherwise, [create a custom administrator role](https://knowledge.workspace.google.com/admin/users/create-edit-and-delete-custom-admin-roles) that includes **Reports**, then [assign the role](https://knowledge.workspace.google.com/admin/users/assign-specific-admin-roles) to the account that authorizes the connection. **Reports** is listed under **Reports** in the privilege list.
   - To ingest Vault audit activity, include the **Google Vault Access All Logs** privilege on the same custom role, under **Vault**.
4. Access to a Google Cloud project where you can enable the Admin SDK API and create OAuth credentials.
5. A supported edition for each Google Workspace application that requires one. Lakewatch writes these applications into the combined `activities` table:
   - Drive and Keep activity require a Business or Enterprise edition. See the [Admin SDK Reports API reference](https://developers.google.com/workspace/admin/reports/reference/rest/v1/activities/list).
   - Access Transparency activity requires Frontline Plus, Enterprise Plus, Education Standard, Education Plus, or Enterprise Essentials Plus. See [Access Transparency](https://support.google.com/a/answer/9230474?hl=en).
   - Vault activity requires a Google Vault add-on license. See [Google Vault licensing](https://support.google.com/a/answer/13851268?hl=en).

## Known limitations

- The connector ingests audit activity from the Admin SDK Reports API. It doesn't ingest mailbox contents, Google Drive files, or other Google Workspace resources.
- Historical lookback can't exceed 179 days. Google retains audit activity reports for 180 days. See [Choose how far back to ingest](<../api_connectors.md#choose-how-far-back-to-ingest>).
- The connector supports OAuth user-to-machine (U2M) authentication. OAuth M2M, username and password authentication, and API key authentication aren't supported.
- Google limits each Google Account and OAuth client combination to 100 refresh tokens. Creating another token invalidates the oldest token.
