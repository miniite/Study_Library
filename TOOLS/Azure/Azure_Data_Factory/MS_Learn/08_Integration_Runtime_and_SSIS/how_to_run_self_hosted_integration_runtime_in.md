---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_run_self_hosted_integration_runtime_in"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-run-self-hosted-integration-runtime-in-windows-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to run Self-Hosted Integration Runtime in Windows container

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-run-self-hosted-integration-runtime-in-windows-container)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to run Self-Hosted Integration Runtime in Windows container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-run-self-hosted-integration-runtime-in-windows-container](https://learn.microsoft.com/en-us/azure/data-factory/how-to-run-self-hosted-integration-runtime-in-windows-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory provides Windows container support for the Self-Hosted Integration Runtime. You can [download the Docker Build source code](https://github.com/Azure/Azure-Data-Factory-Integration-Runtime-in-Windows-Container) and combine the building and running process in your own continuous delivery pipeline. 

> **Tip**
> This article explains how to run the Self-Hosted Integration Runtime in a Windows container on a compatible physical or virtual machine. If you don't want to manage infrastructure, you can run the Self-Hosted Integration Runtime on Azure App Service. For more information, see the [Azure Data Factory self-hosted integration runtime on App Service](https://github.com/Azure-Samples/azure-data-factory-runtime-app-service) sample.

## Prerequisites 

- [Windows container requirements](https://learn.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/system-requirements)
- Docker version 2.3 or later 
- Self-Hosted Integration Runtime Version 5.2.7713.1 or later

## Get started 

1. [Install Docker and enable Windows containers.](https://learn.microsoft.com/en-us/virtualization/windowscontainers/quick-start/set-up-environment)

1. [Download the container image source code from GitHub.](https://github.com/Azure/Azure-Data-Factory-Integration-Runtime-in-Windows-Container)

1. If you need to use a specific version of the SHIR, you can download it and move it to the *SHIR* folder.

   Otherwise, skip this step. The container image build process downloads the latest version of the SHIR automatically.

1. Open your folder in the shell: 

   ```console
   cd "yourFolderPath"
   ```

1. Build the Windows container image:

   ```console
   docker build . -t "yourDockerImageName" 
   ```

1. Run the container with specific arguments by passing environment variables:

   ```console
    docker run -d -e AUTH_KEY=<ir-authentication-key> \
    [-e NODE_NAME=<ir-node-name>] \
    [-e ENABLE_HA={true|false}] \
    [-e HA_PORT=<port>] \
    [-e ENABLE_AE={true|false}] \
    [-e AE_TIME=<expiration-time-in-seconds>] \
    <yourDockerImageName>   
   ```

|Name|Necessity|Default|Description|
|---|---|---|---|
| `AUTH_KEY` | Required | | The authentication key for the self-hosted integration runtime. |
| `NODE_NAME` | Optional | `hostname` | The specified name of the node. |
| `ENABLE_HA` | Optional | `false` | The flag to enable high availability and scalability.<br/> It supports up to 4 nodes registered to the same IR when `HA` is enabled, otherwise only 1 is allowed. |
| `HA_PORT` | Optional | `8060` | The port to set up a high availability cluster. |
| `ENABLE_AE` | Optional | `false` | The flag to enable offline nodes auto-expiration.<br/> If enabled, the expired nodes are removed automatically from the IR when a new node is attempting to register.<br/> Only works when `ENABLE_HA=true`. |
| `AE_TIME` | Optional | `600` |  The expiration time out duration for offline nodes in seconds. <br/>Should be no less than 600 (10 minutes). |

## Container health check

After the 120-second startup period, the health check runs periodically every 30 seconds. It provides the SHIR's health status to the container engine.

## Limitations

Currently we don't support the below features when running the Self-Hosted Integration Runtime in Windows containers:

- HTTP proxy 
- Encrypted node-node communication with TLS/SSL certificate 
- Generate and import backup 
- Daemon service 
- Auto-update 

There's a known issue when hosting an Azure Data Factory self-hosted integration runtime in Azure App Service, where a restart creates a new container instead of reusing the existing one. This causes configuration settings, such as concurrency adjustments, to be lost, changes to the host file for FQDN-to-IP mapping to reset, and the node name to change.

### Related content

- Review [integration runtime concepts in Azure Data Factory](<concepts_integration_runtime/_index.md>).
- Learn how to [create a self-hosted integration runtime in the Azure portal](<create_self_hosted_integration_runtime/_index.md>).
