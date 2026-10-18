---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/azure_managed_identities/06_Upgrade_your_existing_Unity_Catalo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities in Unity Catalog to access storage - Upgrade your existing Unity Catalog metastore to use a managed identity to access its root storage

[← (Recommended for VNet-injected workspaces) Configure trusted access to Azure Storage based on your managed identity](<05_Recommended_for_VNet_injected_work.md>) · [overview ↑](<_index.md>) · section 6/6 of [Use Azure managed identities in Unity Catalog to access storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to use Azure managed identities to connect to Azure Databricks Unity Catalog metastore root storage and other external storage accounts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you have a Unity Catalog metastore that was created using a service principal and you would like to upgrade it to use a managed identity, you can update it using an API call.

1. Create an Access Connector for Azure Databricks and assign it permissions to the storage container that is being used for your Unity Catalog metastore root storage, using the instructions in [Configure a managed identity for Unity Catalog](#config-managed-id).

   You can create the access connector with either a system-assigned managed identity or a user-assigned managed identity.

   Make a note of the access connector's resource ID. If you use a user-assigned managed identity, also make a note of its resource ID.
2. As an account admin, log in to an Azure Databricks workspace that is assigned to the metastore.

   You do not have to be a workspace admin.
3. [Generate a personal access token](https://docs.databricks.com/api/workspace/tokenmanagement).
4. Create an Azure Databricks authentication configuration profile in your local environment that contains the following:

   - The workspace instance name and workspace ID of the workspace where you generated your personal access token.
   - The personal access token value.

   See [Personal access token authentication (legacy)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#token-auth).
5. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) to run the following command to recreate the storage credential.

   Replace the placeholder values:

   - `<credential-name>`: A name for the storage credential.
   - `<access-connector-id>`: Resource ID for the Azure Databricks access connector in the format `/subscriptions/12f34567-8ace-9c10-111c-aea8eba12345/resourceGroups/<resource-group>/providers/Microsoft.Databricks/accessConnectors/<connector-name>`
   - `<managed-identity-id>`: If you created the access connector using a user-assigned managed identity, specify the resource ID of the managed identity.
   - `<profile-name>`: The name of your Azure Databricks authentication configuration profile.

   ```bash
   databricks storage-credentials create --json '{
     "name\": "<credential-name>",
     "azure_managed_identity": {
       "access_connector_id": "<access-connector-id>",
       "managed_identity_id": "<managed-identity-id>"
     }
   }' --profile <profile-name>
   ```
6. Make a note of the storage credential ID in the response.
7. Run the following Databricks CLI command to retrieve the `metastore_id`. Replace `<profile-name>` with the name of your Azure Databricks authentication configuration profile.

   ```bash
   databricks metastores summary --profile <profile-name>
   ```
8. Run the following Databricks CLI command to update the metastore with the new root storage credential.

   Replace the placeholder values:

   - `<metastore-id>`: The metastore ID that you retrieved in the previous step.
   - `<storage-credential-id>`: The storage credential ID.
   - `<profile-name>`: The name of your Azure Databricks authentication configuration profile.

   ```bash
   databricks metastores update <metastore-id> \
   --storage-root-credential-id <storage-credential-id> \
   --profile <profile-name>
   ```
