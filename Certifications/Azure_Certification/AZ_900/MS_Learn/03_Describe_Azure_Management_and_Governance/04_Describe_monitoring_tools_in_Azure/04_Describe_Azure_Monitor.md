---
id: "Certifications/Azure_Certification/AZ_900/MS_Learn/03_Describe_Azure_Management_and_Governance/04_Describe_monitoring_tools_in_Azure/04_Describe_Azure_Monitor"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/MS_Learn/03_Describe_Azure_Management_and_Governance/04_Describe_monitoring_tools_in_Azure"
tools: ["Azure"]
source: "Microsoft Learn (MicrosoftDocs/learn), text CC BY 4.0, images (c) Microsoft - local personal study copy."
---

# Describe Azure Monitor

**L4 Advanced** · [↑ Describe monitoring tools in Azure](<_index.md>) · Part of AZ-900 · Source: Microsoft Learn module `describe-monitoring-tools-azure`

Azure Monitor is a platform for collecting, analyzing, and acting on data from your Azure resources and applications. It works with Azure, on-premises, and multicloud environments.

The following diagram illustrates the breadth of Azure Monitor:

*(image not available: An illustration showing the flow of information that Azure Monitor uses to provide monitoring and data visualization.)*

Azure Monitor gathers logs and metrics from your applications, operating systems, and network layers, stores that data centrally, and makes it available through dashboards, queries, and alerts.

## Azure Log Analytics

Log Analytics is the tool in the Azure portal where you write and run queries against the data Azure Monitor collects. You can do simple filtering, like finding all errors in the last hour, or run advanced analytics to visualize trends over time.

## Azure Monitor Alerts

Alerts notify you when Azure Monitor detects that a condition you defined has been met. You create an alert rule that specifies the condition, and an action group that controls who gets notified and what happens next.

*(image not available: Screenshot of Azure Monitor Alerts showing total alerts, and then the alerts grouped by severity.)*

Alerts can be metric-based or log-based. For example, a metric alert can send you an email when a VM's CPU stays above 80%, while a log alert can watch for a specific error pattern across multiple resources. Action groups are reusable across Azure Monitor, Service Health, and Azure Advisor.

## Application Insights

Application Insights is an Azure Monitor feature that monitors the performance and usage of your web applications, whether they run in Azure, on-premises, or in another cloud.

You can set up Application Insights by adding an SDK to your application code or by enabling the Application Insights agent without code changes.

Application Insights can monitor:

 -  Request rates, response times, and failure rates
 -  Dependency calls and their performance
 -  Page load times, user counts, and session trends
 -  Server performance counters such as CPU, memory, and network usage

You can also set up availability tests that send synthetic requests to your application so you know it's responding, even during low-traffic periods.
