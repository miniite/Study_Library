---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_amazon_rds_for_oracle/09_Upgrade_the_Amazon_RDS_for_Oracle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Amazon RDS for Oracle by using Azure Data Factory or Azure Synapse Analytics - Upgrade the Amazon RDS for Oracle connector

[← Data type mapping for Amazon RDS for Oracle](<08_Data_type_mapping_for_Amazon_RDS_f.md>) · [Differences between Amazon RDS for Oracle version 2.0 and version 1.0 →](<10_Differences_between_Amazon_RDS_for.md>) · section 9/10 of [Copy data from Amazon RDS for Oracle by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Learn how to copy data from Amazon RDS for Oracle to supported sink stores, using Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle](https://learn.microsoft.com/en-us/azure/data-factory/connector-amazon-rds-for-oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here are steps that help you upgrade the Amazon RDS for Oracle connector: 

1. In **Edit linked service** page, select version 2.0 and configure the linked service by referring to [Linked service properties version 2.0](#version-20). 

    For the authentication related properties including username and password, specify the original values in the corresponding fields in version 2.0. Other connection properties such as host, port, and Amazon RDS for Oracle Service Name/Amazon RDS for Oracle SID in version 1.0 are now parameters of the [`server` property in version 2.0](#server-property-configuration).

    For example, if you configure the version 1.0 linked service as shown below:
    
    ![Screenshot of version 1.0 linked service.](<../../_media/version_1_linked_service_d948fc.png>)
    
    ```json
    { 
        "name": "AmazonRdsForOracleLinkedService", 
        "properties": { 
            "type": "AmazonRdsForOracle", 
            "typeProperties": { 
                "connectionString": "host=amazonrdsfororaclesample.com;port=1521;servicename=db1" 
            }, 
            "connectVia": { 
                "referenceName": "<name of Integration Runtime>", 
                "type": "IntegrationRuntimeReference" 
            } 
        } 
    }
    ```
    
    The identical version 2.0 linked service configuration using **Easy Connect (Plus) Naming** is: 
    
    ![Screenshot of linked service using easy connector (Plus) naming.](<../../_media/easy_connect_naming_linked_service_a60e77.png>)
    
    ```json
    { 
        "name": "AmazonRdsForOracleLinkedService", 
        "properties": { 
            "type": "AmazonRdsForOracle", 
            "version": "2.0", 
            "typeProperties": { 
                "server": "amazonrdsfororaclesample.com:1521/db1",  
                "username": "<user name>",  
                "password": "<password>",  
                "authenticationType": "<authentication type>" 
            }, 
            "connectVia": { 
                "referenceName": "<name of Integration Runtime>", 
                "type": "IntegrationRuntimeReference" 
            } 
        } 
    } 
    ```
    
    The identical version 2.0 linked service configuration using **Connector Descriptor** is:
    
    ![Screenshot of linked service using connector descriptor.](<../../_media/connector_descriptor_linked_service_d97860.png>)
    
    ```json
    { 
        "name": "AmazonRdsForOracleLinkedService", 
        "properties": { 
            "type": "AmazonRdsForOracle", 
            "version": "2.0", 
            "typeProperties": { 
                "server": "(DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST= amazonrdsfororaclesample.com)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=db1)))",  
                "username": "<user name>",  
                "password": "<password>",  
                "authenticationType": "<authentication type>" 
            }, 
            "connectVia": { 
                "referenceName": "<name of Integration Runtime>", 
                "type": "IntegrationRuntimeReference" 
            } 
        } 
    } 
    ```

    > **Tip**
    > Azure Key Vault is supported for the `server` property. You can edit the linked service JSON to add the Azure Key Vault reference, as shown below:<br>
    > ![Screenshot of using Azure Key Vault in server.](<../../_media/azure_key_vault_server_14c14e.png>) 

    Note that: 
    
    - If you use **Oracle Service Name** in version 1.0, you can use **Easy Connect (Plus) Naming** or **Connector Descriptor** as the server format in version 2.0.  
    
    - If you use **Oracle SID** in version 1.0, you need to use **Connector Descriptor** as the server format in version 2.0.  
    
    - For some additional connection properties in version 1.0, we provide alternative properties or parameters in the `server` property in version 2.0. You can refer to the table below to upgrade the version 1.0 properties.
    
        | Version 1.0 | Version 2.0 | 
        |:--- |:--- |
        | encryptionmethod| PROTOCOL (parameter in `server`) | 
        | tnsnamesfile | TNS_ADMIN (environment variable supported on the self-hosted integration runtime)  | 
        | servername | server  | 
        | enablebulkload<br>Value: 1, 0 | enableBulkLoad <br>Value: true, false | 
        | fetchtswtzastimestamp<br>Value: 1, 0 | fetchTswtzAsTimestamp <br>Value: true, false | 
        | alternateservers | DESCRIPTION_LIST  (parameter in `server`) | 
        | arraysize | fetchSize  | 
        | cachedcursorlimit | statementCacheSize | 
        | connectionretrycount | RETRY_COUNT (parameter in `server`) | 
        | initializationstring | initializationString  | 
        | logintimeout | CONNECT_TIMEOUT (parameter in `server`) | 
        | cryptoprotocolversion | SSL_VERSION (parameter in `server`) | 
        | truststore | WALLET_LOCATION (parameter in `server`) | 
    
        For example, if you use `alternateservers` in version 1.0, you can set the `DESCRIPTION_LIST` parameter in the server property in version 2.0:
    
        Version 1.0 linked service using `alternateservers`:
    
        ```json
        {
            "name": "AmazonRdsForOracleV1",
            "properties": {
                "type": "AmazonRdsForOracle",
                "typeProperties": {
                    "connectionString": "host=amazonrdsfororaclesample.com;port=1521;servicename=db1;alternateservers=(HostName= amazonrdsfororaclesample2.com:PortNumber=1521:SID=db2,HostName=255.201.11.24:PortNumber=1522:ServiceName=db3)"
                }
            }
        }
        ```
        
        Identical version 2.0 linked service using `DESCRIPTION_LIST` parameter in **Connector Descriptor**:
    
        ```json
        {
            "name": "AmazonRdsForOracleV2",
            "properties": {
                "type": "AmazonRdsForOracle",
                "version": "2.0",
                "typeProperties": {
                    "server": "(DESCRIPTION_LIST=(DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=amazonrdsfororaclesample.com)(PORT=1521))(CONNECT_DATA=(SERVICE_NAME=db1)))(DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=amazonrdsfororaclesample2.com)(PORT=1521))(CONNECT_DATA=(SID=db2)))(DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=255.201.11.24)(PORT=1522))(CONNECT_DATA=(SERVICE_NAME=db3))))",
                    "username": "<user name>",  
                    "password": "<password>",  
                    "authenticationType": "<authentication type>" 
                }
            }
        }
        ```

2. The data type mapping for the Amazon RDS for Oracle linked service version 2.0 is different from that for the version 1.0. To learn the latest data type mapping, see [Data type mapping for Amazon RDS for Oracle](#data-type-mapping-for-amazon-rds-for-oracle). 

    An additional connection property `supportV1DataTypes` in version 2.0 can reduce upgrade difficulties caused by data type changes. Setting this property to `true` ensures that the data type in version 2.0 remains consistent with version 1.0.
