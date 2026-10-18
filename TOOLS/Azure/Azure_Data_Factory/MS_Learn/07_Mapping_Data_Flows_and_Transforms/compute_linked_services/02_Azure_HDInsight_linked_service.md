---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/compute_linked_services/02_Azure_HDInsight_linked_service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute environments supported by Azure Data Factory and Synapse pipelines - Azure HDInsight linked service

[← HDInsight compute environment](<01_HDInsight_compute_environment.md>) · [Azure Batch linked service →](<03_Azure_Batch_linked_service.md>) · section 2/8 of [Compute environments supported by Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn about compute environments that can be used with Azure Data Factory and Synapse Analytics pipelines (such as Azure HDInsight) to transform or process data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create an Azure HDInsight linked service to register your own HDInsight cluster with a data factory or Synapse workspace.

### Example using Basic Authentication

```json
{
    "name": "HDInsightLinkedService",
    "properties": {
      "type": "HDInsight",
      "typeProperties": {
        "clusterUri": " https://<hdinsightclustername>.azurehdinsight.net/",
        "userName": "username",
        "password": {
            "value": "passwordvalue",
            "type": "SecureString"
          },
        "linkedServiceName": {
              "referenceName": "AzureStorageLinkedService",
              "type": "LinkedServiceReference"
        }
      },
      "connectVia": {
        "referenceName": "<name of Integration Runtime>",
        "type": "IntegrationRuntimeReference"
      }
    }
  }
```

### Example using System assigned managed identity

```json
{
    "name": "HDInsightLinkedService",
    "properties": {
      "type": "HDInsight",
      "typeProperties": {
        "clusterUri": " https://<hdinsightclustername>.azurehdinsight.net/",
        "clusterAuthType": "SystemAssignedManagedIdentity",
        "linkedServiceName": {
              "referenceName": "AzureStorageLinkedService",
              "type": "LinkedServiceReference"
        }
      },
      "connectVia": {
        "referenceName": "<name of Integration Runtime>",
        "type": "IntegrationRuntimeReference"
      }
    }
  }
```

### Example using User assigned managed identity

```json
{
    "name": "HDInsightLinkedService",
    "properties": {
      "type": "HDInsight",
      "typeProperties": {
        "clusterUri": " https://<hdinsightclustername>.azurehdinsight.net/",
         "clusterAuthType": "UserAssignedManagedIdentity",
         "credential": {
                "referenceName": "CredentialName",
                "type": "CredentialReference"
            },
        "linkedServiceName": {
              "referenceName": "AzureStorageLinkedService",
              "type": "LinkedServiceReference"
        }
      },
      "connectVia": {
        "referenceName": "<name of Integration Runtime>",
        "type": "IntegrationRuntimeReference"
      }
    }
  }
```

### Properties
| Property          | Description                                                  | Required |
| ----------------- | ------------------------------------------------------------ | -------- |
| type              | The type property should be set to **HDInsight**.            | Yes      |
| clusterUri        | The URI of the HDInsight cluster.                            | Yes      |
| username          | Specify the name of the user to be used to connect to an existing HDInsight cluster. | Yes      |
| password          | Specify password for the user account.                       | Yes      |
| linkedServiceName | Name of the Azure Storage linked service that refers to the Azure blob storage used by the HDInsight cluster. <p>Currently, you cannot specify an Azure Data Lake Storage (Gen 2) linked service for this property. If the HDInsight cluster has access to the Data Lake Store, you can access data in the Azure Data Lake Storage (Gen 2) from Hive/Pig scripts. </p> | Yes      |
| isEspEnabled      | Specify '*true*' if the HDInsight cluster is [Enterprise Security Package](https://learn.microsoft.com/en-us/azure/data-factory/../hdinsight/domain-joined/apache-domain-joined-architecture) enabled. Default is '*false*'. | No       |
| connectVia        | The Integration Runtime to be used to dispatch the activities to this linked service. You can use Azure Integration Runtime or Self-hosted Integration Runtime. If not specified, it uses the default Azure Integration Runtime. <br />For Enterprise Security Package (ESP) enabled HDInsight cluster use a self-hosted integration runtime, which has a line of sight to the cluster or it should be deployed inside the same Virtual Network as the ESP HDInsight cluster. | No       |
| clusterAuthType   | Specify the HDInsight cluster authentication type. Supported auth types are "BasicAuth", "SystemAssignedManagedIdentity", "UserAssignedManagedIdentity". | Required for using Managed Identity auth. If field is not there, will default to BasicAuth      |
| credential        | Specify the credential reference containing Managed Identity object information for the HDInsight cluster. | Only required for "UserAssignedManagedIdentity" auth      |

#### Authentication
The Azure Storage linked service for ADLS Gen2 now supports system-assigned and user-assigned managed identities in addition to the existing authentication methods. This support is available by default when using Azure Integration Runtime (Azure IR) and is supported in Self-hosted Integration Runtime (SHIR) starting from version 5.55.9306.2 or later.
For Azure Blob Storage, the Azure Storage linked service continues to support only account key authentication.
Cluster managed identity authentication is also now available by default when using Azure IR and supported on SHIR beginning with version 5.58 or later. When creating a cluster, only one authentication method can be used per cluster. For details on creating and managing clusters with managed identity, see [Create and manage Azure HDInsight cluster with Entra ID authentication](https://learn.microsoft.com/en-us/azure/data-factory/../hdinsight/hdinsight-with-entra-authentication/create-clusters-with-entra)

> **Important**
> HDInsight supports multiple Hadoop cluster versions that can be deployed. Each version choice creates a specific version of the Hortonworks Data Platform (HDP) distribution and a set of components that are contained within that distribution. The list of supported HDInsight versions keeps being updated to provide latest Hadoop ecosystem components and fixes. Make sure you always refer to latest information of [Supported HDInsight version and OS Type](https://learn.microsoft.com/en-us/azure/data-factory/../hdinsight/hdinsight-component-versioning#supported-hdinsight-versions) to ensure you are using supported version of HDInsight. 
>
> **Important**
> Currently, HDInsight linked services does not support HBase, Interactive Query (Hive LLAP), Storm. 
>
