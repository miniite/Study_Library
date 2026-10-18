---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/enable_customer_managed_key/03_Enable_customer_managed_keys"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Encrypt Azure Data Factory with customer-managed keys - Enable customer-managed keys

[← Prerequisites - configure Azure Key Vault and generate keys](<02_Prerequisites_configure_Azure_Key.md>) · [Customer managed key and continuous integration and continuous deployment →](<04_Customer_managed_key_and_continuou.md>) · section 3/4 of [Encrypt Azure Data Factory with customer-managed keys](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Enhance Data Factory security with Bring Your Own Key (BYOK)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key](https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Post factory creation in Data Factory UI

This section walks through the process to add customer managed key encryption in Data Factory UI, _after_ factory is created.

> **Note**
> A customer-managed key can only be configured on an empty data Factory. The data factory can't contain any resources such as linked services, pipelines and data flows. It is recommended to enable customer-managed key right after factory creation.

> **Important**
> This approach does not work with managed virtual network enabled factories. Consider the [alternative route](#during-factory-creation-in-azure-portal), if you want to encrypt such factories.

1. Make sure that data factory's Managed Service Identity (MSI) has _Get_, _Unwrap Key_ and _Wrap Key_ permissions to Key Vault.

1. Ensure the Data Factory is empty. The data factory can't contain any resources such as linked services, pipelines, and data flows. For now, deploying customer-managed key to a non-empty factory will result in an error.

1. To locate the key URI in the Azure portal, navigate to Azure Key Vault, and select the Keys setting. Select the wanted key, then select the key to view its versions. Select a key version to view the settings

1. Copy the value of the Key Identifier field, which provides the URI
  ![Screenshot of getting key URI from Key Vault.](<../../_media/04_get_key_identifier_bdb6f8.png>)

1. Launch Azure Data Factory portal, and using the navigation bar on the left, jump to Data Factory Management Portal

1. Select the __Customer managed key__ icon
  ![Screenshot how to enable Customer-managed Key in Data Factory UI.](<../../_media/05_customer_managed_key_configuration_893a06.png>)

1. Enter the URI for customer-managed key that you copied before

1. Select __Save__ and customer-managed key encryption is enabled for Data Factory

### During factory creation in Azure portal

This section walks through steps to add customer managed key encryption in Azure portal, _during_ factory deployment.

To encrypt the factory, Data Factory needs to first retrieve customer-managed key from Key Vault. Since factory deployment is still in progress, Managed Service Identity (MSI) isn't available yet to authenticate with Key Vault. As such, to use this approach, customer needs to assign a user-assigned managed identity (UA-MI) to data factory. We will assume the roles defined in the UA-MI and authenticate with Key Vault.

To learn more about user-assigned managed identity, see [Managed identity types](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/overview#managed-identity-types) and [Role assignment for user assigned managed identity](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/how-to-manage-ua-identity-portal).

1. Make sure that User-assigned Managed Identity (UA-MI) has _Get_, _Unwrap Key_ and _Wrap Key_ permissions to Key Vault

1. Under __Advanced__ tab, check the box for _Enable encryption using a customer managed key_
  ![Screenshot of Advanced tab for data factory creation experience in Azure portal.](<../../_media/06_user_assigned_managed_identity_eb9d4d.png>)

1. Provide the url for the customer managed key stored in Key Vault

    >**Tip**
    >If you don't pass the key version in the URL after the final '/' (for example: `https://mykeyvault.vault.azure.net/keys/cmk/`), the version will always default to the latest if the key is updated in the future.
    >
    >Currently this is only supported using the Azure portal.

1. Select an appropriate user assigned managed identity to authenticate with Azure Key Vault.

1. Continue with your factory deployment.

## Update Key Version

When you create a new version of a key, update data factory to use the new version:

1. Locate the URI for the new key version through Azure Key Vault Portal:
    1. Navigate to Azure Key Vault, and select the Keys setting.
    1. Select the wanted key, then select the key to view its versions.
    1. Select a key version to view the settings.

1. Copy the value of the Key Identifier field, which provides the URI.

1. Launch Azure Data Factory portal, and using the navigation bar on the left, select the Data Factory Management Portal.

1. Select the __Customer-managed key__ setting.

1. Enter the URI for customer-managed key that you copied before.

1. Select __Save__ and Data Factory will now encrypt with the new key version.

## Use a different key

To change key used for Data Factory encryption, you have to manually update the settings in Azure Data Factory:

1. Locate the URI for the new key version through Azure Key Vault Portal:
    1. Navigate to Azure Key Vault, and select the Keys setting.
    1. Select the wanted key, then select the key to view its versions.
    1. Select a key version to view the settings.

1. Copy the value of the Key Identifier field, which provides the URI.

1. Launch Azure Data Factory portal, and using the navigation bar on the left, select the Data Factory Management Portal.

1. Select the __Customer-managed key__ setting.

1. Enter the URI for select that you copied before.

1. Select __Save__ and Data Factory will now encrypt with the new key version.

## Disable Customer-managed Keys

By design, once the select feature is enabled, you can't remove the extra security step. We will always expect a customer provided key to encrypt factory and data.
