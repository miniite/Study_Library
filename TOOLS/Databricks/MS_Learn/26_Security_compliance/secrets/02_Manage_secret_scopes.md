---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secrets/02_Manage_secret_scopes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secret management - Manage secret scopes

[← Secrets overview](<01_Secrets_overview.md>) · [Manage secrets →](<03_Manage_secrets.md>) · section 2/5 of [Secret management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use Databricks secrets to securely store and manage sensitive information like credentials, API keys, and tokens.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A secret scope is collection of secrets identified by a name. Databricks recommends aligning secret scopes to roles or applications rather than individuals.

There are two types of secret scope:

- **Azure Key Vault-backed**: You can reference secrets stored in an [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/key-vault-overview) using Azure Key Vault-backed secret scopes. Azure Key Vault-backed secret scope is a read-only interface to the Key Vault. You must manage secrets in Azure Key Vault-backed secret scopes in Azure.
- **Databricks-backed**: A Databricks-backed secret scope is stored in an encrypted database owned and managed by Azure Databricks.

Important

Azure Key Vault-backed secret scopes only support the **Vault access policy** permission model. Azure role-based access control (RBAC) is not supported. If your key vault uses Azure RBAC, switch its permission model to **Vault access policy** before creating an Azure Key Vault-backed secret scope.

After creating a secret scope, you can assign permissions to grant users access to read, write, and manage secret scopes.

### Create an Azure Key Vault-backed secret scope

This section describes how to create an Azure Key Vault-backed secret scope using the Azure portal and the Azure Databricks workspace UI. You can also create an Azure Key Vault-backed secret scope using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

#### Requirements

- You must have an Azure key vault instance. If you do not have a key vault instance, follow the instructions in [Create a Key Vault using the Azure portal](https://learn.microsoft.com/en-us/azure/key-vault/general/quick-create-portal).
- You must have the Key Vault Contributor, Contributor, or Owner role on the Azure key vault instance that you want to use to back the secret scope.

Note

Creating an Azure Key Vault-backed secret scope requires the Contributor or Owner role on the Azure key vault instance even if the Azure Databricks service has previously been granted access to the key vault.

If the key vault exists in a different tenant than the Azure Databricks workspace, the Azure AD user who creates the secret scope must have [permission to create service principals](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal#permissions-required-for-registering-an-app) in the key vault's tenant. Otherwise, the following error occurs:

```
Unable to grant read/list permission to Databricks service principal to KeyVault 'https://xxxxx.vault.azure.net/': Status code 403, {"odata.error":{"code":"Authorization_RequestDenied","message":{"lang":"en","value":"Insufficient privileges to complete the operation."},"requestId":"XXXXX","date":"YYYY-MM-DDTHH:MM:SS"}}
```

#### Configure your Azure key vault instance for Azure Databricks

1. Log in to the Azure Portal, find and select the Azure key vault instance.
2. Under **Settings**, click the **Access configuration** tab.
3. Set **Permission model** to **Vault access policy**.

   Note

   Creating an Azure Key Vault-backed secret scope grants the **Get** and **List** permissions to the application ID for the Azure Databricks service using Vault access policies.
4. Under **Settings**, select **Networking**.
5. In **Firewalls and virtual networks** set **Allow access from:** to **Allow public access from specific virtual networks and IP addresses**.

   Under **Exception**, check **Allow trusted Microsoft services to bypass this firewall**.

   Note

   You can also set **Allow access from:** to **Allow public access from all networks**.

#### Create an Azure Key Vault-backed secret scope

1. Go to `https://<databricks-instance>#secrets/createScope`. Replace `<databricks-instance>` with the [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>) of your Azure Databricks deployment. This URL is case sensitive. For example, `scope` in `createScope` must use an uppercase `S`).

   ![Create scope](<../../_media/azure_kv_scope_9ba823_aef7f5.png>)
2. Enter the name of the secret scope. Secret scope names are case insensitive.
3. In **Manage Principal** select **Creator** or **All workspace users** to specify which users have the MANAGE permission on the secret scope.

   The MANAGE permission allows users to read, write, and grant permissions on the scope. Your account must have the [Premium plan](https://databricks.com/product/pricing/platform-addons) to choose **Creator**.
4. Enter the **DNS Name** (for example, `https://databrickskv.vault.azure.net/`) and **Resource ID**, for example:

   ```
   /subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourcegroups/databricks-rg/providers/Microsoft.KeyVault/vaults/databricksKV
   ```

   These properties are available from the **Settings > Properties** tab of an Azure Key Vault in your Azure portal.
5. Click **Create**.
6. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) `databricks secrets list-scopes` command to verify that the scope was created successfully.

### Create a Databricks-backed secret scope

This section describes how to create a secret scope using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) (version 0.205 and above). You can also use the [Secrets API](https://docs.databricks.com/api/workspace/secrets).

Secret scope names:

- Must be unique within a workspace.
- Must consist of alphanumeric characters, dashes, underscores, `@`, and periods, and can not exceed 128 characters.
- Are case insensitive.

Secret scope names are considered non-sensitive and are readable by all users in the workspace.

To create a scope using the Databricks CLI:

```bash
databricks secrets create-scope <scope-name>
```

By default, scopes are created with MANAGE permission for the user who created the scope. After you have created a Databricks-backed secret scope, you can add secrets to it.

### List secret scopes

To list the existing scopes in a workspace using the CLI:

```bash
databricks secrets list-scopes
```

You can also list secret scopes using the [Secrets API](https://docs.databricks.com/api/workspace/secrets).

### Delete a secret scope

Deleting a secret scope deletes all secrets and ACLs applied to the scope. To delete a scope using the CLI, run the following:

```bash
databricks secrets delete-scope <scope-name>
```

You can also delete a secret scope using the [Secrets API](https://docs.databricks.com/api/workspace/secrets).
