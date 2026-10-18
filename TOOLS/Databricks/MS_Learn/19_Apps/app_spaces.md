---
id: "TOOLS/Databricks/MS_Learn/19_Apps/app_spaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-spaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App Spaces

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-spaces)

<!-- explainer:start -->
> **From Microsoft Learn** - Use App Spaces to govern who can build apps, how apps authenticate, and which resources they can access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-spaces](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/app-spaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Governed agentic app-building** from the **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

An App Space is a governance boundary where admins define who can create and use apps, what permissions those apps have, and which spend policies apply to them.

Instead of having developers define resources and set permissions for each app, an App Space enables admins to configure permissions for groups of app developers.

App developers use [Genie App Builder](<genie_app_builder.md>) to build apps in an App Space.

## Why use App Spaces

As coding agents make it easier to build apps, more people across an organization are creating them. App Spaces let business and other nontechnical users create apps that access data without breaking your organization's governance model. An admin defines the guardrails (identities, scopes, and resources) one time for a group of builders, and every app built in the space inherits them.

## Create an App Space

You must be a workspace admin to create an App Space. You can create one in either of these ways:

- In the Databricks Apps UI, click **App Spaces**, then **+ New Space**.
- Use the Azure Databricks REST API or the Terraform provider.

Note

You can't change an App Space's name after you create it.

## Configure an App Space

As a workspace admin, you can configure:

- **User authorization**: what apps can do on behalf of users.
- **Serverless usage policy**: the serverless usage policy for apps in the space.
- **Permissions**: who can create apps in the space.

### User authorization

User authorization, sometimes referred to as on-behalf-of-user (OBO) authorization, allows a Databricks app to act with the identity of the signed-in user. The app can only reach data and resources the user is already permitted to access, within the scopes you allow. See [Configure authorization in a Databricks app](<auth/_index.md>).

An App Space lets admins restrict the roles and scopes that can be used with user authorization. Use user authorization when access should follow each user's existing Azure Databricks permissions, such as for Unity Catalog tables, Genie spaces and agents, or dashboards.

#### Role-based access control

Use role-based access control (RBAC) to limit app permissions and sharing. You can allow users to choose a role when signing in to an app, or require users to assume a specific role to use apps in the space.

In Azure Databricks, a role is implemented as a group. Group members can assume the role automatically. Other users need **Assume** permission. See [Role-based access control (RBAC)](<../26_Security_compliance/rbac.md>).

| **Setting** | **Who can use apps** | **User authorization permissions** |
| --- | --- | --- |
| **Any role** | Anyone the developer shares their app with | The role chosen by the user when signing in to the app |
| **Only the selected role** | Users who can assume the selected role (if the app has been shared with them) | Only the selected role |

For example:

- An App Space uses **Only the selected role** with the group `emea-sales`.
- Jane Doe is a member of `emea-sales`.
- The app developer shares their app with Jane Doe.
- Jane must assume the `emea-sales` role to sign in to the app.
- With user authorization, the app has access only to what `emea-sales` can access (within allowed scopes), even if Jane Doe has additional grants and permissions.

Note

- To use **Only the selected role**, enable RBAC at the account and workspace levels.
- Only account groups can be used with role restrictions.
- Developers still have control over sharing their apps, even if a role is chosen.
- Assigning a role to an App Space does *not* grant users any new permissions. Users must simply have access to that role to use the app, even if a developer has shared their app with the user.

#### Scopes

Apps that use user authorization must declare specific authorization scopes to limit what the app can do on the user's behalf. See [Configure authorization in a Databricks app](<auth/_index.md>).

In an App Space, you control the scopes that each app requests.

By default, a new App Space uses the **Data + AI** preset, which allows the following 11 scopes:

- `sql:restricted-query`
- `genie`
- `catalog.catalogs:read`
- `catalog.schemas:read`
- `catalog.tables:read`
- `files`
- `model-serving`
- `ai-functions`
- `ai-gateway`
- `mcp.external`
- `mcp.functions`

You can view or edit the selected scopes when you create or configure an App Space.

### Serverless usage policy

Apps in a space run under a serverless usage policy. See [Cost management tools on Azure Databricks](<../25_Administration/usage.md>).

### Permissions

The following permissions control who can work in an App Space:

| **Permission** | **Grants the ability to** |
| --- | --- |
| `CAN CREATE APP` | Develop apps in the space |
| `CAN MANAGE` | Modify the space's settings |
| `CAN READ` | View the space, but not create apps in it (or necessarily use apps in it) |

## Example use cases

You can shape an App Space around how a group works:

| **Type** | **Description** |
| --- | --- |
| **Public apps** | Apps shareable with anyone in the workspace. Can only access data and resources available to every workspace user. |
| **Team apps** | Apps built by a specific team, aligned with its existing role, infrastructure, data, and permissions. |
| **Project apps** | Apps associated with a defined project or engagement, sharing its provisioned tables, warehouses, pipelines, and access boundaries. |

## Additional resources

- [Genie App Builder](<genie_app_builder.md>)
- [Configure authorization in a Databricks app](<auth/_index.md>)
