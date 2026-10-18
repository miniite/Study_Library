---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_data_consistency/03_Monitoring"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-data-consistency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data consistency verification in copy activity - Monitoring

[← Configuration](<02_Configuration.md>) · [overview ↑](<_index.md>) · section 3/3 of [Data consistency verification in copy activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about how to enable data consistency verification in a copy activity in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-data-consistency](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-data-consistency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Output from copy activity
After the copy activity runs completely, you can see the result of data consistency verification from the output of each copy activity run:

```json
"output": {
            "dataRead": 695,
            "dataWritten": 186,
            "filesRead": 3,  
            "filesWritten": 1, 
            "filesSkipped": 2, 
            "throughput": 297,
            "logFilePath": "myfolder/a84bf8d4-233f-4216-8cb5-45962831cd1b/",
            "dataConsistencyVerification": 
           { 
                "VerificationResult": "Verified", 
                "InconsistentData": "Skipped" 
           } 
        }

```
You can see the details of data consistency verification from "dataConsistencyVerification property".

Value of **VerificationResult**: 
-   **Verified**:  Your copied data has been verified to be consistent between source and destination store. 
-   **NotVerified**: Your copied data hasn't been verified to be consistent because you haven't enabled the validateDataConsistency in copy activity. 
-   **Unsupported**: Your copied data hasn't been verified to be consistent because data consistency verification isn't supported for this particular copy pair. 

Value of **InconsistentData**: 
-   **Found**: The copy activity has found inconsistent data. 
-   **Skipped**: The copy activity has found and skipped inconsistent data. 
-   **None**: The copy activity hasn't found any inconsistent data. It can be either because your data has been verified to be consistent between source and destination store or because you disabled validateDataConsistency in copy activity. 

### Session log from copy activity

If you configure to log the inconsistent file, you can find the log file from this path: `https://[your-blob-account].blob.core.windows.net/[path-if-configured]/copyactivity-logs/[copy-activity-name]/[copy-activity-run-id]/[auto-generated-GUID].csv`.  The log files are the csv files. 

The schema of a log file is as following:

Column | Description 
-------- | -----------  
Timestamp | The timestamp when the service skips the inconsistent files.
Level | The log level of this item. It is in 'Warning' level for the item showing file skipping.
OperationName | The copy activity operational behavior on each file. It is 'FileSkip' to specify the file to be skipped.
OperationItem | The file name to be skipped.
Message | More information to illustrate why files being skipped.

The example of a log file is as following: 
```
Timestamp, Level, OperationName, OperationItem, Message
2020-02-26 06:22:56.3190846, Warning, FileSkip, "sample1.csv", "File is skipped after read 548000000 bytes: ErrorCode=DataConsistencySourceDataChanged,'Type=Microsoft.DataTransfer.Common.Shared.HybridDeliveryException,Message=Source file 'sample1.csv' is changed by other clients during the copy activity run.,Source=,'." 
```
From the log file above, you can see sample1.csv has been skipped because it failed to be verified to be consistent between source and destination store. You can get more details about why sample1.csv becomes inconsistent is because it was being changed by other applications when the copy activity is copying at the same time.

## Related content

See the other Copy Activity articles:

- [Copy activity overview](<../copy_activity_overview/_index.md>)
- [Copy activity fault tolerance](<../copy_activity_fault_tolerance/_index.md>)
