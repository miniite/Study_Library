---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/context_based_ingress/03_Context_based_ingress_control_core"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Context-based ingress control - Context-based ingress control core concepts

[← Workspace-level vs account-level policies](<02_Workspace_level_vs_account_level_p.md>) · [Relationship with other controls →](<04_Relationship_with_other_controls.md>) · section 3/4 of [Context-based ingress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This article explains how context-based ingress control lets you control who can reach your Databricks workspace endpoints based on identity, network source, and API scope.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Network sources

A network source defines the origin of requests. Supported types include:

**Public access policy:**

- **All public IPs**: Any public internet source.
- **Selected IPs**: Specific IPv4 addresses or CIDR ranges.
- **Partner platforms** (Beta): IPs that third-party apps ([Power BI](https://www.microsoft.com/download/details.aspx?id=56519), [Tableau Cloud](https://help.tableau.com/current/pro/desktop/publish_tableau_online_ip_authorization.htm), and [dbt platform](https://docs.getdbt.com/docs/cloud/about-cloud/access-regions-ip-addresses)) use to connect to Azure Databricks. Azure Databricks manages and updates these IP lists automatically.

**Private access policy:**

- **All registered private endpoints**: Any registered private endpoint in the account.
- **Selected private endpoints**: Specific registered private endpoints in the account.

- **Azure workspace Private Link**: In workspace policy deny rules only. Denies access to all `databricks_ui_api` endpoints.
- **All private access**: In workspace policy deny rules only. Denies access to all `databricks_ui_api` and registered endpoints.

To use context-based ingress policies for inbound private connectivity, an account admin must turn on **Context-Based Ingress: Workspace Private Access Policies** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

**Cross-workspace access** (Beta): Controls which source workspaces can reach this workspace over serverless traffic, using the same identities and allow and deny rules as other network sources.

- **Selected workspaces**: Only the workspaces whose IDs you list.

You can also leave this policy in compatibility mode, in which case it does not govern cross-workspace ingress and the workspace's pre-existing network controls apply. To configure cross-workspace access on both the ingress and egress sides, and to review its limitations, see [Cross-workspace access](<../cross_workspace_access.md>).

### Access types

Rules apply to different incoming request scopes. Each scope represents a category of incoming requests that you can allow or deny:

**Workspace-level policy access types:**

- **Workspace UI**: Browser access to the workspace.
- **API**: Programmatic access through Azure Databricks APIs, including SQL endpoints (JDBC / ODBC). You can target any of the following:
  - All APIs.
  - A specific API scope, using **IN**. For example, you can specify apps, dashboard, or model serving.
  - All API scopes except selected ones, using **NOT IN**.
- **Apps runtime**: Allow or deny access to Databricks Apps deployments. See [Databricks Apps](<../../19_Apps/databricks_apps.md>). Only the **All users and service principals** identity option is supported for this access type.

- **Lakebase runtime**: Connections to Lakebase database instances. See [Lakebase](<../../08_Lakebase_Postgres/projects.md>). Only the **All users and service principals** identity option is supported for this access type.

**Account-level policy access types** (Beta):

- **Account UI**: Browser access to account-level resources (for example, the account console and account-level Genie One).
- **Account API**: Programmatic access through Azure Databricks account APIs.

### Identities

Rules can target different identity types. For the **Apps runtime** and **Lakebase runtime** access types, the only supported option is **All users and service principals**.

In the account-level policy, the only supported option is **All users and service principals**.

- **All users and service principals**: Both human users and automation.
- **All users**: Human users only.
- **All service principals**: Automation identities only.
- **Selected identities**: Specific users or service principals.

### Rule evaluation

- **Default deny**: In restricted mode, access is denied unless explicitly allowed.
- **Deny before allow**: Deny rules let you define exceptions to your allow rules.
- **Default workspace-level policy**: Each account has a default workspace-level ingress policy applied to all eligible workspaces without an explicit policy assignment.

## Enforcement modes

Context-based ingress policies enable two modes:

- **Enforced for all products**: Azure Databricks actively applies rules and blocks violating requests.
- **Dry run mode for all products**: Azure Databricks logs violations but does not block requests. Use this mode to evaluate policy impact before enforcing.

Note

A network policy supports only one enforcement mode at a time.

Databricks recommends starting in dry run mode to observe the policy's impact before switching it to enforced.

## Auditing

Denied or dry-run requests are logged in the `system.access.inbound_network` system table. If you don't have access to system tables, a metastore admin can grant you permissions. See [Grant access to system tables](<../../25_Administration/system_tables/_index.md>).

Each log entry includes:

- Event time
- Workspace ID
- Rule label (of the rule that denied the request)
- Request type
- Identity
- Network source
- Access type (DENIED or DRY\_RUN\_DENIAL)

Query these logs to verify your rules work as expected and to catch unexpected access attempts.
