---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/security_and_access_control_troubleshoot_guid/04_Common_errors_and_messages_Unable"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse Analytics security and access control issues - Common errors and messages - Unable to register IR authentication key on Self-hosted VMs due to private link

[← Common errors and messages - Invalid or empty authentication key issue after public network access is disabled](<03_Common_errors_and_messages_Invalid.md>) · [Common errors and messages - Service private DNS zone overrides Azure Resource Manager DNS resolution causing 'Not found' error →](<05_Common_errors_and_messages_Service.md>) · section 4/8 of [Troubleshoot Azure Data Factory and Synapse Analytics security and access control issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to troubleshoot security and access control issues in Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### Symptoms

You're unable to register the IR authentication key on the self-hosted VM because the private link is enabled. You receive the following error message:

"Failed to get service token from ADF service with key *************** and time cost is: 0.1250079 second, the error code is: InvalidGatewayKey, activityId is: XXXXXXX and detailed error message is Client IP address isn't valid private ip Cause Data factory couldn't access the public network thereby not able to reach out to the cloud to make the successful connection."

#### Cause

The issue could be caused by the VM in which you're trying to install the self-hosted IR. To connect to the cloud, ensure that public network access is enabled.

#### Resolution

**Solution 1**
 
To resolve the issue, do the following:

1. Go to the [Factories - Update](https://learn.microsoft.com/en-us/rest/api/datafactory/Factories/Update) page.

1. At the upper right, select the **Try it** button.
1. Under **Parameters**, complete the required information. 
1. Under **Body**, paste the following property:

    ```
    { "tags": { "publicNetworkAccess":"Enabled" } }
    ```
1. Select **Run** to run the function. 

1. Under **Parameters**, complete the required information. 

1. Under **Body**, paste the following property:
    ```
    { "tags": { "publicNetworkAccess":"Enabled" } }
    ``` 

1. Select **Run** to run the function. 
1. Confirm that **Response Code: 200** is displayed. The property you pasted should be displayed in the JSON definition as well.

1. Add the IR authentication key again in the integration runtime.

**Solution 2**

To resolve the issue, go to [Azure Private Link](<../../12_Security/data_factory_private_link/_index.md>).

Try to enable public network access on the user interface, as shown in the following screenshot:

**Azure Data Factory**
![Screenshot of the 'Enabled' control for 'Allow public network access' on the Networking pane.](<../../_media/enable_public_network_access_1f87d4.png>)

**Synapse Analytics**
![Screenshot of the 'Enabled' control for 'Allow public network access' on the Networking pane.](<../../_media/enable_public_network_access_synapse_96026b.png>)

---
