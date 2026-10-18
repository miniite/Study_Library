---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/access_requests"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/access-requests"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access requests

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/access-requests)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how request for access (RFA) lets users request privileges on Unity Catalog objects from anywhere in Databricks, how requests are routed, and how requesters and reviewers track and review those requests.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/access-requests](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/access-requests); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The request for access (RFA) feature lets users request privileges for Unity Catalog objects from anywhere in Azure Databricks. This page explains how access requests work, where users can request permissions, how requests are routed, and how requesters and reviewers track and review those requests. To configure destinations, see [Configure access request destinations](<access_request_destinations.md>).

## How does request for access (RFA) work?

RFA enables governed self-service access to Unity Catalog objects.

- Users request access to objects from wherever they work in Azure Databricks. See [How users can request permissions](#request-permissions).
- Admins choose where to route access requests. This can be an assigned reviewer or a third-party tool. See [How requests are routed](#destinations).
- Requesters, reviewers, and metastore admins track request status in Catalog Explorer. See [Track access requests](#track-access-requests).
- Reviewers approve or decline requests. They provision access via direct grant or group membership. See [Review an access request](#approve-request).

## How users can request permissions

When a user attempts to interact with a Unity Catalog object they don't have permissions on, they can request access from several in-product surfaces: Catalog Explorer, SQL editor and notebooks, dashboards, Genie One, and Genie Agents.

Users can request access for themselves, a service principal, another user, or a group.

When a user requests a privilege such as `SELECT`, Azure Databricks automatically checks prerequisite privileges (`USE CATALOG` and `USE SCHEMA`). If any are missing, Azure Databricks generates additional requests and routes them to the parent objects' approvers.

### Catalog Explorer

Users with the `BROWSE` privilege can navigate the catalog tree, open an object's page, and request additional privileges. If the user doesn't have the `BROWSE` privilege, they can be sent a direct URL to the object's page where they can request access.



### SQL editor and notebooks

When a query or command fails with an `INSUFFICIENT_PERMISSIONS` error, the error message includes a **Request access** option that pre-fills the request with the referenced tables.

![SQL query failing with an INSUFFICIENT_PERMISSIONS error and a Request access affordance.](<../_media/permission_error_2a0799_21196d.png>)

### Dashboards

When a dashboard runs without embedded credentials and the user lacks access to the underlying datasets, the widget surfaces a **Request access** modal.



### Genie One

When Genie One needs to read a table the user doesn't have access to, it helps the user file the request for access. By default, Genie One prepares a `SELECT` request on the user's behalf. If an admin configured a redirect URL, Genie One shows the link.

![Genie One Review access request dialog with the table, reviewers, SELECT privilege, and justification.](<../_media/genie_one_rfa_f20d05_2d3413.png>)

### Genie Agents

When a Genie Agent connects to data sources that the user lacks permissions on, the agent displays a `PERMISSION_DENIED` banner with a **Request access** modal for the inaccessible tables.

![Genie agent with a Request access modal listing inaccessible tables.](<../_media/geniespace_rfa_e4e3a7_30c59c.png>)

## How requests are routed

When users request access to an object in Unity Catalog, the request is sent to one or more configured destinations. If multiple destinations are configured on an object, the request is routed to all of them.

For the list of access request destinations and how they work, see [destination types](<access_request_destinations.md#destination-types>) and [how destinations are resolved](<access_request_destinations.md#destination-resolution>).

## What happens after a request is submitted

After a request is submitted, requesters can track its status, and reviewers can approve or decline it. A request stays open until a reviewer acts on it or it expires:

- **After 3 days**: Email reminders are sent to the original email destinations. Slack, Microsoft Teams, webhook, and redirect URL destinations don't receive reminders.
- **After 7 days**: Unanswered requests expire.

### Track access requests

Requesters, reviewers, and metastore admins can track requests from the **Requests** page in Catalog Explorer. The **Requests** entry appears for users who have at least one incoming or outgoing request, and always appears for metastore admins.

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. On the Catalog Explorer homepage, click **Requests**.
3. Select a view from the drop-down menu:
   - **My requests**: Requests you submitted, including on behalf of groups or service principals, and requests others submitted for you. Available to any user.
   - **Review queue**: The requests routed to you, available to any user whose email address is set as a destination. Provision or decline requests from this queue.
   - **All requests**: A metastore-wide track record of every request and its current state. Available to metastore admins.

![Catalog Explorer Requests page showing the Review queue with request statuses.](<../_media/access_requests_tracking_7d7bce_72959e.png>)

Azure Databricks doesn't import approvals made outside of Azure Databricks. Requests routed to an external system show as **Managed externally**.

Azure Databricks retains tracked requests for 365 days from when they're submitted. Resolving a request doesn't reset this period.

For a record of every access request and destination configuration, see [Request for access events](<../25_Administration/audit_logs_05dc40/_index.md>) in the audit log reference.

### Review an access request

To review an access request, follow the link sent to your access request destination, or open the request from the **Review queue** on the **Requests** page. See [Track access requests](#track-access-requests). Azure Databricks checks that the reviewer has permission to grant access when they approve a request. However, any user who opens the review link and signs in to the workspace can decline it.

![Review access request summary with request details and Decline and Provision buttons.](<../_media/review_access_request_bf2e29_0c0bf6.png>)

To grant the request, click **Provision**, and then select one of the following approval methods:

- **Add principal to group(s)**: Use group membership to grant access. If your groups are identity provider-synced, you can still grant access this way, but the membership change doesn't sync back to your identity provider or close the request there.
- **Grant privileges to principal**: Grant the privilege directly. The principal can be a group.

![Approval method options to add the principal to groups or grant privileges directly.](<../_media/grant_using_preset_454aed_55adb8.png>)

To decline the request, click **Decline** and enter a mandatory reason.

![Decline an access request by entering a required reason for the requester.](<../_media/decline_access_request_e63fee_0556d7.png>)

When a reviewer approves or declines a request, the requester and the user the request was made for receive a notification email.
