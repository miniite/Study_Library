---
id: "TOOLS/Databricks/MS_Learn/23_Developers/aad_token_manual/03_Use_tokens_with_Databricks_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get Microsoft Entra ID tokens manually - Use tokens with Databricks APIs

[← Get tokens for service principals](<02_Get_tokens_for_service_principals.md>) · [Refresh tokens →](<04_Refresh_tokens.md>) · section 3/5 of [Get Microsoft Entra ID tokens manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to manually generate Microsoft Entra ID access tokens for users and service principals to authenticate with Databricks REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After generating a token, use it with the Databricks REST API.

### Service principals in the workspace

If your service principal is already added to the workspace using the [Service Principals API](https://docs.databricks.com/api/workspace/serviceprincipals/create) or [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/service-principals-commands):

#### Databricks CLI

```bash
databricks clusters list -p <profile-name-with-token>
```

#### curl

```bash
curl -X GET \
-H 'Authorization: Bearer <access-token>' \
https://<databricks-instance>/api/2.0/clusters/list
```

### Service principals with Azure role

If your service principal has the `Contributor` or `Owner` role on the workspace resource in Azure but isn't in the Azure Databricks workspace yet:

1. Get a management token for Azure Resource Manager:

   ```bash
   curl -X POST -H 'Content-Type: application/x-www-form-urlencoded' \
   https://login.microsoftonline.com/<tenant-id>/oauth2/token \
   -d 'client_id=<client-id>' \
   -d 'grant_type=client_credentials' \
   -d 'resource=https%3A%2F%2Fmanagement.core.windows.net%2F' \
   -d 'client_secret=<client-secret>'
   ```
2. Call the Databricks API with both tokens:

   ```bash
   curl -X GET \
   -H 'Authorization: Bearer <databricks-access-token>' \
   -H 'X-Databricks-Azure-SP-Management-Token: <management-access-token>' \
   -H 'X-Databricks-Azure-Workspace-Resource-Id: /subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.Databricks/workspaces/<workspace-name>' \
   https://<databricks-instance>/api/2.0/clusters/list
   ```

After first authentication, the service principal becomes a workspace admin.
