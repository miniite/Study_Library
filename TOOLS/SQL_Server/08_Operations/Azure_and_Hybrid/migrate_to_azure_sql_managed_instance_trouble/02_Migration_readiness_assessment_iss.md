---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migrate_to_azure_sql_managed_instance_trouble/02_Migration_readiness_assessment_iss"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot issues when migrating to Azure SQL Managed Instance - Migration readiness assessment issues

[← Arc agent version](<01_Arc_agent_version.md>) · [View Azure activity log for migration issues →](<03_View_Azure_activity_log_for_migrat.md>) · section 2/7 of [Troubleshoot issues when migrating to Azure SQL Managed Instance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to troubleshoot common issues when migrating SQL Server databases to Azure SQL Managed Instance using SQL Server migration in Azure Arc.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migrate-to-azure-sql-managed-instance-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The system runs [migration readiness assessments](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-assessment) every Sunday at 11 PM (23:00) local to the server. Assessments for SQL Server instances newly enabled by Azure Arc can take several days to appear in the Azure portal. Use **Run assessment** to trigger an on-demand assessment. The assessment appears after a few minutes.

If the database migration readiness assessments page is blank in the Azure portal, the scheduled assessment likely didn't run, or there was a problem running the assessment on the SQL Server instance. Disabling the Arc agent prevents assessments from running. Ensure the Arc agent is enabled. For more information, see [Change assessment settings](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-assessment#change-assessment-settings).

Consider the following known issue:
- When `xp_cmdshell` is enabled and used, the assessment records a warning for SQL Managed Instance because you can still migrate the database. However, it disrupts the functionality of the object that specifically uses `xp_cmdshell`. Use the remediation guidance provided in the assessment to mitigate the issue.

Contact [Microsoft Support](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request) if you run into any of the following issues:

- The assessment reports don't appear in the portal even after the scheduled time.
- Performance data availability doesn't increase after one week of gathering data.
