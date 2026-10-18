---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migrate_to_azure_sql_managed_instance_trouble/03_View_Azure_activity_log_for_migrat"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot issues when migrating to Azure SQL Managed Instance - View Azure activity log for migration issues

[← Migration readiness assessment issues](<02_Migration_readiness_assessment_iss.md>) · [New databases unavailable in the Azure portal →](<04_New_databases_unavailable_in_the_A.md>) · section 3/7 of [Troubleshoot issues when migrating to Azure SQL Managed Instance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to troubleshoot common issues when migrating SQL Server databases to Azure SQL Managed Instance using SQL Server migration in Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The activity log in the Azure portal, when accessed from a resource, provides insight into resource-level events that occur in Azure. This insight includes information about when you modify or delete resources, as well as details about service health and other important events.

When troubleshooting migration issues to Azure SQL Managed Instance by using SQL Server migration in Azure Arc, the Activity log is a valuable resource to identify problems and understand the sequence of events that led up to an issue.

To access the activity log in the Azure portal for your SQL Server instance enabled by Azure Arc resource, follow these steps:
1. Go to your [SQL Server instance enabled by Azure Arc resource](https://portal.azure.com/#view/Microsoft_Azure_ArcCenterUX/ArcCenterMenuBlade/~/sqlServerInstances) in the Azure portal.
1. Select **Activity log** from the resource menu:

   ![Screenshot of the activity log highlighted for a SQL Server instance resource in the Azure portal.](<../../../_media/activity_log_f72866.png>)

You can also access the subscription-level activity log for a broader view of events across all resources in your subscription by selecting the notification bell icon of the top navigation bar and then selecting **More events in the activity log**:

![Screenshot of the notification bell icon highlighted in the Azure portal.](<../../../_media/notification_bell_ce12cb.png>)

Select an event from the activity log to open a pane of event details. Use the **Summary** and **JSON** tabs to view detailed information about the event, including particular error messages. If you create a support request, communicate this information with as much detail as possible.
