---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/how_to_use_azure_key_vault_secrets_pipeline_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-azure-key-vault-secrets-pipeline-activities"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Key Vault secrets in pipeline activities

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-azure-key-vault-secrets-pipeline-activities)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to fetch stored credentials from Azure Key Vault and use them during data factory pipeline runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-azure-key-vault-secrets-pipeline-activities](https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-azure-key-vault-secrets-pipeline-activities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

You can store credentials or secret values in an Azure Key Vault and use them during pipeline execution to pass to your activities.

## Prerequisites

This feature relies on the data factory managed identity.  Learn how it works from [Managed identity for Data Factory](<data_factory_service_identity/_index.md>) and make sure your data factory has one associated.

## Steps

1. Open the properties of your data factory and copy the Managed Identity Application ID value.

    ![Managed Identity Value](<../_media/managedidentity_27c8a8.png>)

2. Open the key vault access policies and add the managed identity permissions to Get and List secrets.

    ![Screenshot that shows the &quot;Access policies&quot; page with the &quot;Add Access Policy&quot; action highlighted.](<../_media/akvaccesspolicies_17bd98.png>)

    ![Key Vault access policies](<../_media/akvaccesspolicies_2_9e1de2.png>)

    Click **Add**, then click **Save**.

3. Navigate to your Key Vault secret and copy the Secret Identifier.

    ![Secret Identifier](<../_media/secretidentifier_8c6b35.png>)

    Make a note of your secret URI that you want to get during your data factory pipeline run.
    
    > **Caution**
    > The secret URI is structured like this: `{vaultBaseUrl}/secrets/{secret-name}/{secret-version}`. The _secret-version_ is optional; the latest version is returned when not specified. It is often desirable to specify a secret URI in a pipeline without a specific version so that the pipeline always uses the latest version of the secret.

4. In your Data Factory pipeline, add a new Web activity and configure it as follows.  

    |Property  |Value  |
    |---------|---------|
    |Secure Output     |True         |
    |URL     |[Your secret URI value]?api-version=7.5        |
    |Method     |GET         |
    |Authentication     |System Assigned Managed Identity         |
    |Resource        |https://vault.azure.net       |

    ![Web activity](<../_media/webactivity_16567d.png>)

    > **Important**
    > You must add **?api-version=7.5** to the end of your secret URI.

    > **Caution**
    > Set the Secure Output option to true to prevent the secret value from being logged in plain text.  Any further activities that consume this value should have their Secure Input option set to true.

5. To use the value in another activity, use the following code expression **@activity('Web1').output.value**.

    ![Code expression](<../_media/usewebactivity_d7bebe.png>)

## Related content

To learn how to use Azure Key Vault to store credentials for data stores and computes, see [Store credentials in Azure Key Vault](<store_credentials_in_key_vault.md>)
