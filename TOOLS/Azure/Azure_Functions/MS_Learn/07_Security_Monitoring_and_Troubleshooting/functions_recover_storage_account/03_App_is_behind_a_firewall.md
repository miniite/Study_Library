---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_recover_storage_account/03_App_is_behind_a_firewall"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot error: "Azure Functions Runtime is unreachable" - App is behind a firewall

[← Storage account is inaccessible](<02_Storage_account_is_inaccessible.md>) · [Container image unavailable →](<04_Container_image_unavailable.md>) · section 3/4 of [Troubleshoot error: "Azure Functions Runtime is unreachable"](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to troubleshoot an invalid storage account. It describes various causes for a specific runtime error.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account](https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your function app might be unreachable for either of the following reasons:

- Your function app is hosted in an [internally load balanced App Service Environment](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/environment/create-ilb-ase) and it's configured to block inbound internet traffic.

- Your function app has [inbound IP restrictions](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>) that are configured to block internet access.

The Azure portal makes calls directly to the running app to fetch the list of functions, and it makes HTTP calls to the Kudu endpoint. Platform-level settings under the **Platform Features** tab are still available.

To verify your ASE configuration:

1. Go to the network security group (NSG) of the subnet where the ASE resides.
1. Validate the inbound rules to allow traffic that's coming from the public IP of the computer where you're accessing the application.

You can also use the portal from a computer that's connected to the virtual network that's running your app or to a virtual machine that's running in your virtual network.

For more information about inbound rule configuration, see [Networking considerations for an App Service Environment](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/environment/network-info#network-security-groups).

## Container errors on Linux

For function apps that run on Linux in a container, the `Azure Functions runtime is unreachable` error can occur as a result of problems with the container. Use the following procedure to review the container logs for errors:

1. Navigate to the Kudu endpoint for the function app, which is located at `https://<FUNCTION_APP>.scm.azurewebsites.net`, where `<FUNCTION_APP>` is the name of your app.

1. Download the Docker logs .zip file and review the contents on your local computer.

1. Check for any logged errors that indicate that the container is unable to start successfully.
