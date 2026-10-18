---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/29_HDInsight_Error_code_2346"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - HDInsight - Error code: 2346

[← HDInsight - Error code: 2345](<28_HDInsight_Error_code_2345.md>) · [HDInsight - Error code: 2347 →](<30_HDInsight_Error_code_2347.md>) · section 29/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 29/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `Failed to create ODBC connection to the HDI cluster with error message '%message;'.`

- **Cause**: The service tried to establish an Open Database Connectivity (ODBC) connection to the HDI cluster, and it failed with an error.

- **Recommendation**: 

   1. Confirm that you correctly set up your ODBC/Java Database Connectivity (JDBC) connection.
      1. For JDBC, if you're using the same virtual network, you can get this connection from:<br />
        `Hive -> Summary -> HIVESERVER2 JDBC URL`
      1. To ensure that you have the correct JDBC set up, see [Query Apache Hive through the JDBC driver in HDInsight](https://learn.microsoft.com/en-us/azure/data-factory/../hdinsight/hadoop/apache-hadoop-connect-hive-jdbc-driver).
      1. For Open Database (ODB), see [Tutorial: Query Apache Hive with ODBC and PowerShell](https://learn.microsoft.com/en-us/azure/data-factory/../hdinsight/interactive-query/apache-hive-query-odbc-driver-powershell) to ensure that you have the correct setup. 
   1. Verify that Hiveserver2, Hive Metastore, and Hiveserver2 Interactive are active and working. 
   1. Check the Ambari user interface (UI):
      1. Ensure that all services are still running.
      1. From the Ambari UI, check the alert section in your dashboard.
         1. For more information on alerts and resolutions to alerts, see [Managing and Monitoring a Cluster](https://docs.cloudera.com/HDPDocuments/Ambari-2.7.5.0/managing-and-monitoring-ambari/content/amb_predefined_alerts.html).
   1. If these steps are not enough to resolve the issue, contact the Azure HDInsight team.
