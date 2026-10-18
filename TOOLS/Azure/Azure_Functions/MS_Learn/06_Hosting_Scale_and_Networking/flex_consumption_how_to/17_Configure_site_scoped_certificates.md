---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/17_Configure_site_scoped_certificates"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Configure site-scoped certificates

[← Set site update strategy](<16_Set_site_update_strategy.md>) · [View currently supported regions →](<18_View_currently_supported_regions.md>) · section 17/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Flex Consumption introduces site-scoped certificates, a new model where TLS/SSL certificates are scoped to your individual function app rather than shared across apps in the same webspace. The following table shows the supported certificate types and how each one is added to your function app:

| Certificate type | How to add | Counts toward |
| --- | --- | --- |
| [App Service Managed Certificate](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-certificate#create-a-free-managed-certificate) | Created in the portal for a custom domain | Private certificate limit |
| [App Service certificate](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-app-service-certificate) | Purchased through Azure, then imported | Private certificate limit |
| [Certificate imported from Key Vault](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-certificate#import-a-certificate-from-key-vault) | Imported from Azure Key Vault | Private certificate limit |
| Uploaded private certificate (.pfx) | [Uploaded as a PFX file](#add-a-certificate) | Private certificate limit |
| Uploaded public certificate (.cer) | [Uploaded as a CER file](#add-a-certificate) | Public certificate limit |

### Considerations for site-scoped certificates

- Existing apps created before this feature became available don't currently have a migration path for certificates. To use site-scoped certificates, create a new Flex Consumption function app.
- Azure CLI support for managing site-scoped certificates isn't yet available. In the meantime, use the [Azure portal](https://portal.azure.com) or [ARM/Bicep templates](<../../04_Languages_and_Development/functions_infrastructure_as_code/13_Secured_deployments.md#site-scoped-certificates>) to manage certificates.
- Each app supports a maximum of three private certificates and three public certificates.
- Private certificates must be exported as a [password-protected PFX file](https://en.wikipedia.org/w/index.php?title=X.509&section=4#Certificate_filename_extensions) that contains all intermediate certificates and the root certificate in the certificate chain.
- Elliptic Curve Cryptography (ECC) certificates are supported when uploaded as a PFX.
- Because Flex Consumption runs on Linux, your code must load certificates from file paths rather than from the Windows certificate store. First, follow the steps in [Make a certificate accessible to your code](#make-a-certificate-accessible-to-your-code) to load certificates into the runtime environment. Then, for guidance on reading certificate files from your application code, see [Load certificates in Linux/Windows containers](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-ssl-certificate-in-code#load-certificates-in-linuxwindows-containers).

### Add a certificate

You can add certificates to your app in several ways, depending on the certificate type. Add free managed and Azure certificates directly in the portal.

Select one of the following tabs to see how to add a managed, private (.pfx), public (.cer), or Key Vault-managed certificate.

**Bind managed certificate**

To create and bind a free managed certificate for a custom domain:

1. In the [Azure portal](https://portal.azure.com/), go to your function app.

1. In the left menu, expand **Settings** and select **Custom domains**.

1. Select **Add custom domain**.

1. Under **TLS/SSL certificate**, select **App Service Managed Certificate**.

1. Under **TLS/SSL type**, select **SNI SSL**.

1. Complete the domain validation and select **Add**.

    The managed certificate is created and bound to the custom domain automatically. It might take up to 10 minutes for the certificate to be issued.

**Upload private (.pfx)**

To upload a custom private certificate that you obtained:

1. Get a certificate from your own certificate provider.

1. Export the certificate as a [password-protected PFX file](https://en.wikipedia.org/w/index.php?title=X.509&section=4#Certificate_filename_extensions). Include all intermediate certificates in the chain.

1. In the [Azure portal](https://portal.azure.com/), go to your function app.

1. In the left menu, expand **Settings** and select **Certificates**.

1. Select **Bring your own certificates (.pfx)** > **+ Add certificate**.

1. Under **Source**, select **Upload certificate (.pfx)**.

1. Select your .pfx file and enter the certificate password.

1. Provide a **Certificate friendly name** for identification.

1. Select **Validate**, and then select **Add**.

    After the operation finishes, the certificate appears in the **Bring your own certificates (.pfx)** list.

**Import from Key Vault**

If you use [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) to manage your certificates, you can import a PKCS12 certificate from Key Vault into your function app.

> **Important**
> For better security, use a managed identity to authenticate to Key Vault instead of a service principal.

To grant Key Vault access to a managed identity:

1. [Enable a managed identity](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-managed-identity) for your function app if you haven't already:

    ```azurecli
    az functionapp identity assign \
        --resource-group <RESOURCE_GROUP> \
        --name <APP_NAME>
    ```

1. Grant the managed identity the **Key Vault Certificate User** role on your key vault by using RBAC. This approach is recommended over access policies (legacy):

    ```azurecli
    # Get the principal ID of the managed identity
    principalId=$(az functionapp identity show \
        --resource-group <RESOURCE_GROUP> \
        --name <APP_NAME> \
        --query principalId -o tsv)

    # Assign Key Vault Certificate User role
    az role assignment create \
        --role "Key Vault Certificate User" \
        --assignee "$principalId" \
        --scope "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>/providers/Microsoft.KeyVault/vaults/<KEY_VAULT_NAME>"
    ```

    > **Note**
    > If your key vault is configured to disable public access, make sure to select **Allow trusted Microsoft services to bypass this firewall** so that the Azure Functions platform can access the vault. For more information, see [Key Vault firewall-enabled trusted services only](https://learn.microsoft.com/en-us/azure/key-vault/general/network-security#key-vault-firewall-enabled-trusted-services-only).

To import the certificate from your vault:

1. In the [Azure portal](https://portal.azure.com/), go to your function app.

1. In the left menu, expand **Settings** and select **Certificates**.

1. Select **Bring your own certificates (.pfx)** > **+ Add certificate**.

1. Under **Source**, select **Import from Key Vault**.

1. Select **Select key vault certificate**, and then choose the **Subscription**, **Key Vault**, and **Certificate**.

1. After you finish with your selection, choose **Select** > **Validate**, and then select **Add**.

    After the operation finishes, the certificate appears in the **Bring your own certificates (.pfx)** list.

> **Note**
> When you update your certificate in a Key Vault entry, the platform background job automatically syncs the updated certificate to your function app within 24 hours.

**Upload public (.cer)**

Public certificates are supported in the `.cer` format. Upload a public certificate to your function app when your code needs to access remote services that require certificate authentication.

1. In the [Azure portal](https://portal.azure.com/), go to your function app.

1. In the left menu, expand **Settings** and select **Certificates**.

1. Select **Public key certificates (.cer)** > **+ Add certificate**.

1. Select your `.cer` file and provide a **Certificate friendly name**.

1. Select **Add**.

---

### Make a certificate accessible to your code

After adding a certificate, you must explicitly make it accessible to your function code.

1. In the [Azure portal](https://portal.azure.com/), go to your function app.

1. In the left menu, expand **Settings** and select **Certificates**.

1. Select **Bring your own certificates (.pfx)** or **Public key certificates (.cer)**.

1. Select **...** (ellipsis) next to the certificate you want to make accessible, and then choose **Make accessible to app code**.

When you enable **Accessible to app code**, the platform loads the certificate into the runtime environment on all instances as a file.

Certificate files are named by thumbprint and placed in these directories:

| Certificate type | Path |
| --- | --- |
| Public certificates (.cer) | `/var/ssl/certs` |
| Private certificates (.pfx) | `/var/ssl/private` |

### Renew or update a certificate

Free managed certificates are automatically renewed by the platform. For all other certificates, how you update an expiring certificate depends on the certificate source:

- **Certificates imported from Key Vault**: When you renew a certificate in Key Vault, the platform background job automatically syncs the updated certificate to your function app within 24 hours. The new certificate version is loaded to all instances without any manual steps.

- **Uploaded certificates**: Upload the new certificate, and then make it accessible to your app code. If your code references the certificate by thumbprint, update any thumbprint references in your code or app settings.
