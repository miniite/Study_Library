---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_configure_shir_for_log_analytics_colle/03_View_Events_and_Performance_counte"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the self-hosted integration runtime (SHIR) for log analytics collection - View Events and Performance counter data in Log Analytics

[← Configure event log and performance counter capture](<02_Configure_event_log_and_performanc.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure the self-hosted integration runtime (SHIR) for log analytics collection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This article describes how to instrument the self-hosted integration runtime for log analytics collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection](https://learn.microsoft.com/en-us/azure/data-factory/how-to-configure-shir-for-log-analytics-collection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To learn how to analyze monitoring data in the Azure Monitor Logs / Log Analytics store by using the Kusto query language (KQL), see [Kusto queries](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_data_factory.md#kusto-queries>).

The two tables where the telemetry is saved are called Perf and Event respectively. The following query checks the row count to see if we have data flowing in. This confirms if the instrumentation described above is working.

### Sample KQL queries

#### Check row counts

```kusto
(
        Event 
        | extend TableName = "Event"
        | summarize count() by TableName
)     
| union
(     
        Perf
        | extend TableName = "Perf"
        | summarize count() by TableName
)
```

#### Query events

##### Retrieve the first 10 event rows

```kusto
Event
| take 10
```

##### Retrieve the event count by message severity

```kusto
Event
| summarize count() by EventLevelName
```

##### Render a pie chart of count by message severity

```kusto
Event
| summarize count() by EventLevelName
| render piechart 
```

##### Retrieve all errors with a particular text string

Here we are searching for all messages that have the word _disconnected_ in them.

```kusto
Event
| where RenderedDescription has "disconnected"
```

##### Multi-table search for a keyword without knowing the schema

The search command is useful when one does not know which column the information is contained in. This query returns all rows from the specified tables that have at least one column that contains the search term. The word is _disconnected_ in this example.

```kusto
search in (Perf, Event) "disconnected"
```

##### Retrieve all events from one specific log journal

In this example we’re narrowing the query to the log journal called **Connectors - Integration Runtime**.

```kusto
Event 
| where EventLog == "Connectors - Integration Runtime"
```

##### Use timespans to restrict query results

This query uses the same query as above but restricts results to those occurring 2 days ago or more recently.

```kusto
Event 
| where EventLog      == "Connectors - Integration Runtime"
  and   TimeGenerated >= ago(2d)
```

#### Query performance counter data

##### Retrieve the first 10 performance counter readings

```kusto
Perf
| take 10
```

##### Retrieve a specific counter with time constraints 

```kusto
Perf
| where     TimeGenerated >= ago(24h)
        and ObjectName    == "Network Adapter"
        and InstanceName  == "Mellanox ConnectX-4 Lx Virtual Ethernet Adapter"
        and CounterName   == "Bytes Received/sec"
```

Performance counters are hierarchical in nature, so be mindful to have enough _where_ predicates in your query to select only the specific counter you need.

##### Retrieve 95th percentile for a given counter binned by 30 minute slices of the last 24 hours

This example is all the counters for a specific network adapter.

```kusto
Perf
| where     TimeGenerated >= ago(24h)
        and ObjectName    == "Network Adapter"
        and InstanceName  == "Mellanox ConnectX-4 Lx Virtual Ethernet Adapter"
| project TimeGenerated, Computer, ObjectName, InstanceName, CounterName, CounterValue
| summarize percentile(CounterValue, 95) by bin(TimeGenerated, 30m), Computer, ObjectName, InstanceName, CounterName
```

##### Use variables for code reusability

Here we are making the object name and counter name a variable so we do not have to change the KQL query body to make changes to those selections later.

```kusto
let pObjectName  = "Memory"; // Required to select the right counter
let pCounterName = "Available MBytes"; // Required to select the right counter
Perf
| where Type == "Perf" and ObjectName == pObjectName and CounterName == pCounterName
| project TimeGenerated, Computer, CounterName, CounterValue
| order by TimeGenerated asc 
| summarize Value=max(CounterValue) by CounterName, TimeStamps=TimeGenerated
```

## Related content

- [Review integration runtime concepts in Azure Data Factory.](<../concepts_integration_runtime/_index.md>)
- Learn how to [create a self-hosted integration runtime in the Azure portal.](<../create_self_hosted_integration_runtime/_index.md>)
