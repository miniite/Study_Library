---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/compute_linked_services/06_Azure_Databricks_linked_service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute environments supported by Azure Data Factory and Synapse pipelines - Azure Databricks linked service

[← Azure Machine Learning linked service](<05_Azure_Machine_Learning_linked_serv.md>) · [Azure Synapse Analytics (Artifacts) linked service →](<07_Azure_Synapse_Analytics_Artifacts.md>) · section 6/8 of [Compute environments supported by Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn about compute environments that can be used with Azure Data Factory and Synapse Analytics pipelines (such as Azure HDInsight) to transform or process data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create **Azure Databricks linked service** to register Databricks workspace that you use to run the Databricks workloads(notebook, jar, python). 
> **Important**
> Databricks linked services supports [Instance pools](https://aka.ms/instance-pools) & System-assigned managed identity authentication.

### Example - Using new job cluster in Databricks

```json
{
    "name": "AzureDatabricks_LS",
    "properties": {
        "type": "AzureDatabricks",
        "typeProperties": {
            "domain": "https://eastus.azuredatabricks.net",
            "newClusterNodeType": "Standard_D3_v2",
            "newClusterNumOfWorker": "1:10",
            "newClusterVersion": "4.0.x-scala2.11",
            "accessToken": {
                "type": "SecureString",
                "value": "YourAccessToken"
            }
        }
    }
}

```

### Example - Using existing Interactive cluster in Databricks

```json
{
    "name": " AzureDataBricksLinkedService",
    "properties": {
      "type": " AzureDatabricks",
      "typeProperties": {
        "domain": "https://westeurope.azuredatabricks.net",
        "accessToken": {
            "type": "SecureString", 
            "value": "YourAccessToken"
          },
        "existingClusterId": "{clusterId}"
        }
}

```

### Properties

| Property             | Description                              | Required                                 |
| -------------------- | ---------------------------------------- | ---------------------------------------- |
| name                 | Name of the Linked Service               | Yes   |
| type                 | The type property should be set to: **Azure Databricks**. | Yes                                      |
| domain               | Specify the Azure Region accordingly based on the region of the Databricks workspace. Example: https://eastus.azuredatabricks.net | Yes                                 |
| accessToken          | Access token is required for the service to authenticate to Azure Databricks. Access token needs to be generated from the databricks workspace. More detailed steps to find the access token can be found [here](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/api/latest/authentication#generate-token)  | No                                       |
| MSI          | Use the service's managed identity (system-assigned) to authenticate to Azure Databricks. You do not need Access Token when using 'MSI' authentication. More details about Managed Identity authentication can be found [here](https://techcommunity.microsoft.com/t5/azure-data-factory/azure-databricks-activities-now-support-managed-identity/ba-p/1922818)  | No                                       |
| existingClusterId    | Cluster ID of an existing cluster to run all jobs on this. This should be an already created Interactive Cluster. You might need to manually restart the cluster if it stops responding. Databricks suggest running jobs on new clusters for greater reliability. You can find the Cluster ID of an Interactive Cluster on Databricks workspace -> Clusters -> Interactive Cluster Name -> Configuration -> Tags. [More details](https://docs.databricks.com/user-guide/clusters/tags.html) | No 
| instancePoolId    | Instance Pool ID of an existing pool in databricks workspace.  | No  |
| newClusterVersion    | The Spark version of the cluster. It creates a job cluster in databricks. | No  |
| newClusterNumOfWorker| Number of worker nodes that this cluster should have. A cluster has one Spark Driver and num_workers Executors for a total of num_workers + 1 Spark nodes. A string formatted Int32, like "1" means numOfWorker is 1 or "1:10" means autoscale from 1 as min and 10 as max.  | No                |
| newClusterNodeType   | This field encodes, through a single value, the resources available to each of the Spark nodes in this cluster. For example, the Spark nodes can be provisioned and optimized for memory or compute intensive workloads. This field is required for new cluster                | No               |
| newClusterSparkConf  | a set of optional, user-specified Spark configuration key-value pairs. Users can also pass in a string of extra JVM options to the driver and the executors via spark.driver.extraJavaOptions and spark.executor.extraJavaOptions respectively. | No  |
| newClusterInitScripts| a set of optional, user-defined initialization scripts for the new cluster. You can specify the init scripts in workspace files (recommended) or via the DBFS path (legacy). | No  |

## Azure SQL Database linked service

You create an Azure SQL linked service and use it with the [Stored Procedure Activity](<../transform_data_using_stored_procedure.md>) to invoke a stored procedure from a pipeline. See [Azure SQL Connector](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/03_Linked_service_properties.md#linked-service-properties>) article for details about this linked service.

## Azure Synapse Analytics linked service

You create an Azure Synapse Analytics linked service and use it with the [Stored Procedure Activity](<../transform_data_using_stored_procedure.md>) to invoke a stored procedure from a pipeline. See [Azure Synapse Analytics Connector](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/04_Linked_service_properties.md#linked-service-properties>) article for details about this linked service.

## SQL Server linked service

You create a SQL Server linked service and use it with the [Stored Procedure Activity](<../transform_data_using_stored_procedure.md>) to invoke a stored procedure from a pipeline. See [SQL Server connector](<../../05_Connectors_and_Data_Movement/connector_sql_server/04_Linked_service_properties.md#linked-service-properties>) article for details about this linked service.
