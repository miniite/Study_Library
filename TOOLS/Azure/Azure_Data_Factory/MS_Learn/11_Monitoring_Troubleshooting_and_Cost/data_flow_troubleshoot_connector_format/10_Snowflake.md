---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_connector_format/10_Snowflake"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot connector and format issues in mapping data flows in Azure Data Factory - Snowflake

[← CSV and Excel format](<09_CSV_and_Excel_format.md>) · [Related content →](<11_Related_content.md>) · section 10/11 of [Troubleshoot connector and format issues in mapping data flows in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn how to troubleshoot data flow problems related to connector and format in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Unable to connect to the Snowflake linked service

#### Symptoms

You encounter the following error when you create the Snowflake linked service in the public network, and you use the autoresolve integration runtime.

`ERROR [HY000] [Microsoft][Snowflake] (4) REST request for URL https://XXXXXXXX.east-us- 2.azure.snowflakecomputing.com.snowflakecomputing.com:443/session/v1/login-request?requestId=XXXXXXXXXXXXXXXXXXXXXXXXX&request_guid=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX` 

![Screenshot that shows the connection fail error.](<../../_media/connection_fail_error_7eb396.png>) 

#### Cause

You haven't applied the account name in the format that is given in the Snowflake account document (including extra segments that identify the region and cloud platform), for example, `XXXXXXXX.east-us-2.azure`. You can refer to this document: [Linked service properties](<../../05_Connectors_and_Data_Movement/connector_snowflake/04_Linked_service_properties.md#linked-service-properties>) for more information.

#### Recommendation

To solve the issue, change the account name format. The role should be one of the roles shown in the following picture, but the default one is **Public**.

![Screenshot that shows the account roles.](<../../_media/account_role_6d99e9.png>) 

### SQL access control error: "Insufficient privileges to operate on schema"

#### Symptoms

When you try to use "import projection", "data preview", etc. in the Snowflake source of data flows, you meet errors like `net.snowflake.client.jdbc.SnowflakeSQLException: SQL access control error: Insufficient privileges to operate on schema`.

#### Cause

You meet this error because of the wrong configuration. When you use the data flow to read Snowflake data, the runtime Azure Databricks (ADB) isn't directly select the query to Snowflake. Instead, a temporary stage are created, and data are pulled from tables to the stage and then compressed and pulled by ADB. This process is shown in the picture below.

![ Screenshot that shows the Snowflake data read model.](<../../_media/snowflake_data_read_model_5a322f.png>) 

So the user/role used in ADB should have necessary permission to do this in the Snowflake. But usually the user/role don't have the permission since the database is created on the share. 

#### Recommendation
To solve this issue, you can create different database and create views on the top of the shared DB to access it from ADB. For more details, please refer to [Snowflake](https://community.snowflake.com/s/question/0D50Z000095ktE4SAI/insufficient-privileges-to-operate-on-schema).

### Failed with an error: "SnowflakeSQLException: IP x.x.x.x isn't allowed to access Snowflake. Contact your local security administrator"

#### Symptoms

When you use snowflake in Azure Data Factory, you can successfully use test-connection in the Snowflake linked service, preview-data/import-schema on Snowflake dataset and run copy/lookup/get-metadata or other activities with it. But when you use Snowflake in the data flow activity, you might see an error like `SnowflakeSQLException: IP 13.66.58.164 is not allowed to access Snowflake. Contact your local security administrator.`

#### Cause

The Azure Data Factory data flow doesn't support the use of fixed IP ranges. For more information, see [Azure Integration Runtime IP addresses](<../../12_Security/azure_integration_runtime_ip_addresses.md>).

#### Recommendation

To solve this issue, you can change the Snowflake account firewall settings with the following steps:

1. You can get the IP range list of service tags from the "service tags IP range download link": [Discover service tags by using downloadable JSON files](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/service-tags-overview#discover-service-tags-by-using-downloadable-json-files).

    ![Screenshot that shows the IP range list.](<../../_media/ip_range_list_95a751.png>) 

1. If you run a data flow in the "southcentralus" region, you need to allow the access from all addresses with name "AzureCloud.southcentralus", for example:

    ![Screenshot that shows how to allow access from all addresses with the certain name.](<../../_media/allow_access_with_name_4af0ce.png>) 

### Queries in the source doesn't work

#### Symptoms

When you try to read data from Snowflake with query, you might see an error like these:

1. `SQL compilation error: error line 1 at position 7 invalid identifier 'xxx'`
2. `SQL compilation error: Object 'xxx' does not exist or not authorized.`

#### Cause

You encounter this error because of your wrong configuration.

#### Recommendation

For Snowflake, it applies the following rules for storing identifiers at creation/definition time and resolving them in queries and other SQL statements:

When an identifier (table name, schema name, column name, etc.) is unquoted, it's stored and resolved in uppercase by default, and it's case-in-sensitive. For example:

![Screenshot that shows the example of unquoted identifier.](<../../_media/unquoted_identifier_e1092c.png>) 

Because it's case-in-sensitive, so you can feel free to use following query to read snowflake data while the result is the same:<br/>
- `Select MovieID, title from Public.TestQuotedTable2`<br/>
- `Select movieId, title from Public.TESTQUOTEDTABLE2`<br/>
- `Select movieID, TITLE from PUBLIC.TESTQUOTEDTABLE2`<br/>

When an identifier (table name, schema name, column name, etc.) is double-quoted, it's stored and resolved exactly as entered, including case as it is case-sensitive, and you can see an example in the following picture. For more details, please refer to this document: [Identifier Requirements](https://docs.snowflake.com/en/sql-reference/identifiers-syntax.html#identifier-requirements).

![Screenshot that shows the example of double quoted identifier.](<../../_media/double_quoted_identifier_76d46e.png>) 

Because the case-sensitive identifier (table name, schema name, column name, etc.) has lowercase character, you must quote the identifier during data reading with the query, for example: <br/>

- Select **"movieId"**, **"title"** from Public.**"testQuotedTable2"**

If you meet up error with the Snowflake query, check whether some identifiers (table name, schema name, column name, etc.) are case-sensitive with the following steps:

1. Sign in to the Snowflake server (`https://{accountName}.azure.snowflakecomputing.com/`, replace {accountName} with your account name) to check the identifier (table name, schema name, column name, etc.).

1. Create worksheets to test and validate the query:
    - Run `Use database {databaseName}`, replace {databaseName} with your database name.
    - Run a query with table, for example: `select "movieId", "title" from Public."testQuotedTable2"`
    
1. After the SQL query of Snowflake is tested and validated, you can use it in the data flow Snowflake source directly.

### The expression type doesn't match the column data type, expecting VARIANT but got VARCHAR 

#### Symptoms

When you try to write data into the Snowflake table, you might meet the following error:

`java.sql.BatchUpdateException: SQL compilation error: Expression type does not match column data type, expecting VARIANT but got VARCHAR`

#### Cause

The column type of input data is string, which is different from the VARIANT type of the related column in the Snowflake sink.

When you store data with complex schemas (array/map/struct) in a new Snowflake table, the data flow type is automatically converted into its physical type VARIANT.

![Screenshot that shows the VARIANT type in a table.](<../../_media/physical_type_variant_28b428.png>) 

The related values are stored as JSON strings, showing in the picture below.

![Screenshot that shows the stored JSON string.](<../../_media/json_string_4db966.png>) 

#### Recommendation

For the Snowflake VARIANT, it can only accept the data flow value that is struct or map or array type. If the value of your input data column is JSON or XML or other strings, use one of the following options to solve this issue:

- **Option-1**: Use [parse transformation](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_parse.md>) before using Snowflake as a sink to covert the input data column value into struct or map or array type, for example:

    ![Screenshot that shows the parse transformation.](<../../_media/parse_transformation_d19e67.png>) 

    > [!Note]
    > The value of the Snowflake column with VARIANT type is read as string in Spark by default.

- **Option-2**: Sign in to your Snowflake server (`https://{accountName}.azure.snowflakecomputing.com/`, replace {accountName} with your account name) to change the schema of your Snowflake target table. Apply the following steps by running the query under each step.
    1. Create one new column with VARCHAR to store the values. <br/>
        ```SQL
        alter table tablename add newcolumnname varchar;
        ```    
    1. Copy the value of VARIANT into the new column. <br/>
    
        ```SQL
        update tablename t1 set newcolumnname = t1."details"
        ```
    1. Delete the unused VARIANT column. <br/>
        ```SQL
        alter table tablename drop column "details";
        ```
    1. Rename the new column to the old name. <br/>
        ```SQL
        alter table tablename rename column newcolumnname to "details";
        ```
