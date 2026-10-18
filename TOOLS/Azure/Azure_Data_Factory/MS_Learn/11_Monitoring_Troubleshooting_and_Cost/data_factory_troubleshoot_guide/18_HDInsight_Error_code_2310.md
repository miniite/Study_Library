---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/18_HDInsight_Error_code_2310"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - HDInsight - Error code: 2310

[← HDInsight - Error code: 2306](<17_HDInsight_Error_code_2306.md>) · [HDInsight - Error code: 2312 →](<19_HDInsight_Error_code_2312.md>) · section 18/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `Failed to submit Spark job. Error: '%message;'`

- **Cause**: The service tried to create a batch on a Spark cluster using Livy API (livy/batch), but received an error.

- **Recommendation**: Follow the error message to fix the issue. If there isn't enough information to get it resolved, contact the HDI team and provide them with the batch ID and job ID, which can be found in the activity run Output in the service Monitoring page. To troubleshoot further, collect the full log of the batch job.

   For more information on how to collect the full log, see [Get the full log of a batch job](https://learn.microsoft.com/en-us/rest/api/hdinsightspark/hdinsight-spark-batch-job#get-the-full-log-of-a-batch-job).
