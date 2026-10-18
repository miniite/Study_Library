---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/manage_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/manage-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dashboard permissions using the Workspace API

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/manage-permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Workspace permissions API to manage dashboard permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/manage-permissions](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/manage-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page demonstrates how to manage dashboard permissions using the Workspace API. Each step includes a sample request and response and explanations about how to use the API tools and properties together. To manage permissions using the UI, see [Share a dashboard](<share/_index.md>).

## Prerequisites

- Set up authentication to access Azure Databricks resources. To learn about authentication options and get setup instructions, see [Authorize access to Azure Databricks resources](<../23_Developers/auth.md>).
- You need the workspace URL(s) that you want to access. See [Workspace instance names, URLs, and IDs](<../05_Workspace_UI/workspace_details.md#workspace-instance-names-urls-and-ids>).
- Familiarity with the [Databricks REST API reference](https://docs.databricks.com/api/workspace/introduction).

## Path parameters

Each endpoint request in this article requires two path parameters, `workspace_object_type` and `workspace_object_id`.

- **`workspace_object_type`**: For AI/BI dashboards, the object type is `dashboards`.
- **`workspace_object_id`**: This corresponds to the `resource_id` associated with the dashboard. You can use the [GET /api/2.0/workspace/list](https://docs.databricks.com/api/workspace/workspace/list) or [GET /api/2.0/workspace/get-status](https://docs.databricks.com/api/workspace/workspace/getstatus) to retrieve that value. It is a 32-character string similar to `01eec14769f616949d7a44244a53ed10`.

See [Step 1: Explore a workspace directory](<workspace_dashboard_api/_index.md>) for an example of listing workspace objects.
See [GET /api/2.0/workspace/list](https://docs.databricks.com/api/workspace/workspace/list) for details about the Workspace List API.

## Get workspace object permission levels

This section uses the **Get workspace object permission levels** endpoint to get the permission levels that a user can have on a dashboard. See [GET /api/workspace/workspace/getpermissionlevels](https://docs.databricks.com/api/workspace/workspace/getpermissionlevels).

In the following example, the request includes sample path parameters described above. The response includes the permissions that can be applied to the dashboard indicated in the request.

```
GET /api/2.0/permissions/dashboards/01eec14769f616949d7a44244a53ed10/permissionLevels

Response:
{
        "permission_levels": [
                {
                        "permission_level": "CAN_READ",
                        "description": "Can view the Lakeview dashboard"
                },
                {
                        "permission_level": "CAN_RUN",
                        "description": "Can view, attach/detach, and run the Lakeview dashboard"
                },
                {
                        "permission_level": "CAN_EDIT",
                        "description": "Can view, attach/detach, run, and edit the Lakeview dashboard"
                },
                {
                        "permission_level": "CAN_MANAGE",
                        "description": "Can view, attach/detach, run, edit, and change permissions of the Lakeview dashboard"
                }
        ]
}
```

## Get workspace object permission details

The **Get workspace object permissions** endpoint gets the assigned permissions on a specific workspace object. See [GET /api/workspace/workspace/getpermissions](https://docs.databricks.com/api/workspace/workspace/getpermissions).

The following example shows a request and response for the dashboard in the previous example. The response includes details about the dashboard and users and groups with permissions on the dashboard. Permissions on this object have been inherited for both items in the `access_control_list` portion of the response. In the first entry, permissions are inherited from a folder in the workspace. The second entry shows permissions inherited by membership in the group, `admins`.

```
GET /api/2.0/permissions/dashboards/01eec14769f616949d7a44244a53ed10

Response:
{
"object_id": "/dashboards/490384175243923",
"object_type": "dashboard",
"access_control_list": [
  {
  "user_name": "first.last@example.com",
  "display_name": "First Last",
  "all_permissions": [
        {
          "permission_level": "CAN_MANAGE",
          "inherited": true,
          "inherited_from_object": [
                        "/directories/2951435987702195"
                ]
        }
]
},
{
"group_name": "admins",
"all_permissions": [
        {
                "permission_level": "CAN_MANAGE",
                "inherited": true,
                "inherited_from_object": [
                        "/directories/"
                ]
        }
]
}
]
}
```

## Set workspace object permissions

You can set permissions on dashboards using the **Set workspace object permissions** endpoint. See [PUT /api/workspace/workspace/setpermissions](https://docs.databricks.com/api/workspace/workspace/setpermissions).

The following example gives CAN EDIT permission to all workspace users for the `workspace_object_id` in the PUT request.

```
PUT /api/2.0/permissions/dashboards/01eec14769f616949d7a44244a53ed10

Request body:

{
"access_control_list": [
{
        "group_name": "users",
        "permission_level": "CAN_EDIT"
}
]
}
```

For AI/BI dashboards, you can use the group `All account users` to assign view permission to all users registered to the Azure Databricks account. See [Share a published dashboard](<share/_index.md>).

## Update workspace object permissions

The **Update workspace object permissions** endpoint performs functions similarly to the **Set workspace object permissions** endpoint. It assigns permissions using a `PATCH` request instead of a `PUT` request.

See [PATCH /api/workspace/workspace/updatepermissions](https://docs.databricks.com/api/workspace/workspace/updatepermissions).

```
PATCH /api/2.0/permissions/dashboards/01eec14769f616949d7a44244a53ed10

Request body:

{
  "access_control_list": [
    {
      "group_name": "account userS",
      "permission_level": "CAN_VIEW"
    }
  ]
}
```
