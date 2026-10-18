---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshooting/03_View_the_PolyBase_query_plan"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and troubleshoot PolyBase - View the PolyBase query plan

[← Monitor PolyBase queries using DMVs](<02_Monitor_PolyBase_queries_using_DMV.md>) · [Hadoop name node high availability →](<04_Hadoop_name_node_high_availability.md>) · section 3/5 of [Monitor and troubleshoot PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - To troubleshoot PolyBase, use these views and DMVs. View PolyBase query plan, monitor nodes in a PolyBase group, and set up Hadoop name node high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In SQL Server 2019 (15.x), you can view the execution plan passed to the external data source using trace flag 6408. For more information, see [How to tell if external pushdown occurred](<../polybase_how_to_tell_pushdown_computation/_index.md>).

In SQL Server 2016 (13.x) or SQL Server 2017 (14.x), this alternative strategy works:

1. In SQL Server Management Studio, enable **Include Actual Execution Plan** (Ctrl + M) and run the query.

1. Select the **Execution plan** tab.

   ![Screenshot from SQL Server Management Studio of a PolyBase query execution plan.](<../../../_media/polybase_query_plan_ea479b.png>)

1. Right-click on the **Remote Query operator** and select **Properties**.

1. Copy and paste the **Remote Query** value into a text editor to view the XML remote query plan. An example is shown below.

The `sql_operation` tags indicate operations within SQL Server. The `dsql_operations` with `operation_types` that aren't "ON" indicate the external operators used by PolyBase Data Movement service.

   ```xml  
   <dsql_query number_nodes="1" number_distributions="8" number_distributions_per_node="8">  
      <sql>ExecuteMemo explain query</sql>  
      <dsql_operations total_cost="0" total_number_operations="6">  
        <dsql_operation operation_type="RND_ID">  
          <identifier>TEMP_ID_74</identifier>  
        </dsql_operation>  
        <dsql_operation operation_type="ON">  
          <location permanent="false" distribution="AllDistributions" />  
          <sql_operations>  
            <sql_operation type="statement">CREATE TABLE [tempdb].[dbo].[TEMP_ID_74] ([SensorKey] INT NOT NULL, [CustomerKey] INT NOT NULL, [GeographyKey] INT, [Speed] FLOAT(53) NOT NULL, [YearMeasured] INT NOT NULL ) WITH(DATA_COMPRESSION=PAGE);</sql_operation>  
          </sql_operations>  
        </dsql_operation>  
        <dsql_operation operation_type="ON">  
          <location permanent="false" distribution="AllDistributions" />  
          <sql_operations>  
            <sql_operation type="statement">EXEC [tempdb].[sys].[sp_addextendedproperty] @name=N'IS_EXTERNAL_STREAMING_TABLE', @value=N'true', @level0type=N'SCHEMA', @level0name=N'dbo', @level1type=N'TABLE', @level1name=N'TEMP_ID_74'</sql_operation>  
          </sql_operations>  
        </dsql_operation>  
        <dsql_operation operation_type="ON">  
          <location permanent="false" distribution="AllDistributions" />  
          <sql_operations>  
            <sql_operation type="statement">UPDATE STATISTICS [tempdb].[dbo].[TEMP_ID_74] WITH ROWCOUNT = 2401, PAGECOUNT = 7</sql_operation>  
          </sql_operations>  
        </dsql_operation>  
        <dsql_operation operation_type="MULTI">  
          <dsql_operation operation_type="STREAMING_RETURN">  
            <operation_cost cost="1" accumulative_cost="1" average_rowsize="24" output_rows="5762.1" />  
            <location distribution="AllDistributions" />  
            <select>SELECT [T1_1].[SensorKey] AS [SensorKey],  
             [T1_1].[CustomerKey] AS [CustomerKey],  
             [T1_1].[GeographyKey] AS [GeographyKey],  
             [T1_1].[Speed] AS [Speed],  
             [T1_1].[YearMeasured] AS [YearMeasured]  
      FROM   (SELECT [T2_1].[SensorKey] AS [SensorKey],  
                     [T2_1].[CustomerKey] AS [CustomerKey],  
                     [T2_1].[GeographyKey] AS [GeographyKey],  
                     [T2_1].[Speed] AS [Speed],  
                     [T2_1].[YearMeasured] AS [YearMeasured]  
              FROM   [tempdb].[dbo].[TEMP_ID_74] AS T2_1  
              WHERE  ([T2_1].[Speed] > CAST (6.50000000000000000E+001 AS FLOAT))) AS T1_1</select>  
          </dsql_operation>  
          <dsql_operation operation_type="ExternalRoundRobinMove">  
            <operation_cost cost="16.594848" accumulative_cost="17.594848" average_rowsize="24" output_rows="19207" />  
            <external_uri>hdfs://<ip address>:8020/Demo/car_sensordata.tbl/</external_uri>  
            <destination_table>[TEMP_ID_74]</destination_table>  
          </dsql_operation>  
        </dsql_operation>  
        <dsql_operation operation_type="ON">  
          <location permanent="false" distribution="AllDistributions" />  
          <sql_operations>  
            <sql_operation type="statement">DROP TABLE [tempdb].[dbo].[TEMP_ID_74]</sql_operation>  
          </sql_operations>  
        </dsql_operation>  
      </dsql_operations>  
   </dsql_query>  
   ```

## Monitor nodes in a PolyBase group

After configuring a set of machines as part of a PolyBase scale out group, you can monitor the status of the machines. For details on creating a scale out group, see [PolyBase scale-out groups](<../polybase_scale_out_groups.md>).

1. Connect to SQL Server on the head node of a group.

1. Run the DMV [sys.dm_exec_compute_nodes (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-nodes-transact-sql) to view all the nodes in the PolyBase Group.

1. Run the DMV [sys.dm_exec_compute_node_status (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-compute-node-status-transact-sql) to view the status of all the nodes in the PolyBase Group.
