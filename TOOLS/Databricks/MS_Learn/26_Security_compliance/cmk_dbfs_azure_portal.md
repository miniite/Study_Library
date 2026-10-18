---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_dbfs_azure_portal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-portal"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for DBFS using the Azure portal

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-portal)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure portal to configure your own encryption key to encrypt the DBFS storage account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-portal](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature is available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

You can use the Azure portal to configure your own encryption key to encrypt the workspace storage account. This article describes how to configure your own key from Azure Key Vault vaults. For instructions on using a key from Azure Key Vault Managed HSM, see [Configure HSM customer-managed keys for DBFS using the Azure portal](<cmk_hsm_dbfs_azure_portal.md>).

For more information about customer-managed keys for DBFS, see [Customer-managed keys for DBFS root](<customer_managed_keys_dbfs.md>).

## Create a key in Azure Key Vault

This section describes how to create a key in your Azure Key Vault. You must use a key vault that is in the same Microsoft Entra ID tenant as your workspace.

If you already have an existing key vault in the same region, you can skip the first step in this procedure. However, be aware that when you use the Azure portal to assign a customer-managed key for DBFS root encryption, the system enables the **Soft Delete** and **Do Not Purge** properties by default for your key vault. For more information about these properties, see [Azure Key Vault soft-delete overview](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview).

1. Create a key vault following the instructions in [Quickstart: Set and retrieve a key from Azure Key Vault using the Azure portal](https://learn.microsoft.com/en-us/azure/key-vault/keys/quick-create-portal).

   The Azure Databricks workspace and the key vault must be in the same region and the same Microsoft Entra ID tenant, but they can be in different subscriptions.
2. Create a key in the key vault, continuing to follow the instructions in the Quickstart.

   DBFS root storage supports RSA and RSA-HSM keys of sizes 2048, 3072 and 4096. For more information about keys, see [About Azure Key Vault keys](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys).
3. Once your key is created, copy and paste the **Key Identifier** into a text editor. You will need it when you configure your key for Azure Databricks.

## Encrypt the workspace storage account using your key

You must have the [Key Vault Contributor role](https://learn.microsoft.com/en-us/azure/key-vault/general/overview-security#managing-administrative-access-to-key-vault) on the Azure Key Vault key.

1. Go to your Azure Databricks service resource in the Azure portal.
2. In the left menu, under **Settings**, select **Encryption**.

   ![Encryption option for Azure Databricks](<../_media/databricks_encryption_azure_95a083_389c85.png>)
3. Select **Use your own key**, enter your key's **Key Identifier**, and select the **Subscription** that contains the key. If no *key version* is provided, the latest version of your key is used. For related information, see the [Azure documentation article on key versions](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview#update-the-key-version).
4. Click **Save** to save your key configuration.

When the encryption is enabled, the system enables **Soft-Delete** and **Purge Protection** on the key vault, creates a managed identity on the DBFS root, and adds an access policy for this identity in the key vault.

Note

If your key vault is using RBAC, grant the Key Vault Crypto Service Encryption User role to your workspace storage account identity on the key vault.

## Regenerate (rotate) keys

When you regenerate a key, you must return to the **Encryption** page in your Azure Databricks service resource, update the **Key Identifier** field with your new key identifier, and click **Save**. This applies to new versions of the same key as well as new keys.

Important

If you delete the key that is used for encryption, the data in the DBFS root cannot be accessed. You can use the Azure Key Vault APIs to [recover deleted keys](https://learn.microsoft.com/en-us/rest/api/keyvault/keys/recover-deleted-key/recover-deleted-key?tabs=HTTP).
