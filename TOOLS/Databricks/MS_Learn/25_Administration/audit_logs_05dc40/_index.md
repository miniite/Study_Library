---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference

**Learn page, split into 81 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

This page provides a comprehensive reference of audit log services and events. The availability of these services depends on how you access the logs:

- The [audit log system table](<../audit_logs.md>) records all events and services listed in this article.
- Azure Monitor's diagnostic settings service does not log all of these services. Services that are unavailable on Azure's diagnostic settings are labeled accordingly.
- The workspace-level and account-level designations only apply to the audit logs system table. Azure diagnostic logs do not include account-level events.

Azure Databricks highly discourages you from moving this data outside the platform because it can expose sensitive data and put your deployment at risk. Due to the nature of audit log contents, you are reminded that you are responsible to maintain the security, and prevent misuse, of any exported audit logs.

Note

Azure Databricks retains a copy of audit logs for up to 1 year for security and fraud analysis purposes.

## Sections (read in order)

1. [Workspace-level events - Authentication events](<01_Workspace_level_events_Authenticat.md>)
2. [Workspace-level events - User and group management events](<02_Workspace_level_events_User_and_gr.md>)
3. [Workspace-level events - Token management events](<03_Workspace_level_events_Token_manag.md>)
4. [Workspace-level events - IP access list events](<04_Workspace_level_events_IP_access_l.md>)
5. [Workspace-level events - Groups events](<05_Workspace_level_events_Groups_even.md>)
6. [Workspace-level events - IAM role events](<06_Workspace_level_events_IAM_role_ev.md>)
7. [Workspace-level events - AI/BI dashboard events](<07_Workspace_level_events_AI_BI_dashb.md>)
8. [Workspace-level events - Alerts events](<08_Workspace_level_events_Alerts_even.md>)
9. [Workspace-level events - Clusters events](<09_Workspace_level_events_Clusters_ev.md>)
10. [Workspace-level events - Cluster libraries events](<10_Workspace_level_events_Cluster_lib.md>)
11. [Workspace-level events - Cluster policy events](<11_Workspace_level_events_Cluster_pol.md>)
12. [Workspace-level events - Serverless compute events](<12_Workspace_level_events_Serverless.md>)
13. [Workspace-level events - Chat events in Genie One](<13_Workspace_level_events_Chat_events.md>)
14. [Workspace-level events - Genie Agent events](<14_Workspace_level_events_Genie_Agent.md>)
15. [Workspace-level events - Instance pool events](<15_Workspace_level_events_Instance_po.md>)
16. [Workspace-level events - Job events](<16_Workspace_level_events_Job_events.md>)
17. [Workspace-level events - Lakeflow pipelines events](<17_Workspace_level_events_Lakeflow_pi.md>)
18. [Workspace-level events - Lakebase Provisioned events](<18_Workspace_level_events_Lakebase_Pr.md>)
19. [Workspace-level events - Lakebase Postgres events](<19_Workspace_level_events_Lakebase_Po.md>)
20. [Workspace-level events - Cloud storage metadata events](<20_Workspace_level_events_Cloud_stora.md>)
21. [Workspace-level events - Ingestion events](<21_Workspace_level_events_Ingestion_e.md>)
22. [Workspace-level events - Zerobus Ingest events](<22_Workspace_level_events_Zerobus_Ing.md>)
23. [Workspace-level events - Data classification events](<23_Workspace_level_events_Data_classi.md>)
24. [Workspace-level events - Data monitoring events](<24_Workspace_level_events_Data_monito.md>)
25. [Workspace-level events - Request for access events](<25_Workspace_level_events_Request_for.md>)
26. [Workspace-level events - Domains events](<26_Workspace_level_events_Domains_eve.md>)
27. [Workspace-level events - Discover Page events](<27_Workspace_level_events_Discover_Pa.md>)
28. [Workspace-level events - Uniform Iceberg REST API events](<28_Workspace_level_events_Uniform_Ice.md>)
29. [Workspace-level events - Predictive optimization events](<29_Workspace_level_events_Predictive.md>)
30. [Workspace-level events - Lakehouse Replay events](<30_Workspace_level_events_Lakehouse_R.md>)
31. [Workspace-level events - DBFS events](<31_Workspace_level_events_DBFS_events.md>)
32. [Workspace-level events - Files events](<32_Workspace_level_events_Files_event.md>)
33. [Workspace-level events - Workspace files events](<33_Workspace_level_events_Workspace_f.md>)
34. [Workspace-level events - Agent evaluation events](<34_Workspace_level_events_Agent_evalu.md>)
35. [Workspace-level events - Knowledge Assistant events](<35_Workspace_level_events_Knowledge_A.md>)
36. [Workspace-level events - Supervisor Agent events](<36_Workspace_level_events_Supervisor.md>)
37. [Workspace-level events - MLflow experiment events](<37_Workspace_level_events_MLflow_expe.md>)
38. [Workspace-level events - MLflow artifacts with ACL events](<38_Workspace_level_events_MLflow_arti.md>)
39. [Workspace-level events - MLflow model registry events](<39_Workspace_level_events_MLflow_mode.md>)
40. [Workspace-level events - Model serving events](<40_Workspace_level_events_Model_servi.md>)
41. [Workspace-level events - Feature store events](<41_Workspace_level_events_Feature_sto.md>)
42. [Workspace-level events - Unity Catalog HTTP connection events](<42_Workspace_level_events_Unity_Catal.md>)
43. [Workspace-level events - AI Search events](<43_Workspace_level_events_AI_Search_e.md>)
44. [Workspace-level events - Databricks SQL events](<44_Workspace_level_events_Databricks.md>)
45. [Workspace-level events - Notebook events](<45_Workspace_level_events_Notebook_ev.md>)
46. [Workspace-level events - Git folder events](<46_Workspace_level_events_Git_folder.md>)
47. [Workspace-level events - Git credential events](<47_Workspace_level_events_Git_credent.md>)
48. [Workspace-level events - Global init scripts events](<48_Workspace_level_events_Global_init.md>)
49. [Workspace-level events - Remote history service events](<49_Workspace_level_events_Remote_hist.md>)
50. [Workspace-level events - Workspace events](<50_Workspace_level_events_Workspace_e.md>)
51. [Workspace-level events - Secrets events](<51_Workspace_level_events_Secrets_eve.md>)
52. [Workspace-level events - SSH events](<52_Workspace_level_events_SSH_events.md>)
53. [Workspace-level events - Web terminal events](<53_Workspace_level_events_Web_termina.md>)
54. [Workspace-level events - Databricks Apps events](<54_Workspace_level_events_Databricks.md>)
55. [Workspace-level events - Marketplace consumer events](<55_Workspace_level_events_Marketplace.md>)
56. [Workspace-level events - Marketplace provider events](<56_Workspace_level_events_Marketplace.md>)
57. [Workspace-level events - Webhook events](<57_Workspace_level_events_Webhook_eve.md>)
58. [Workspace-level events - Partner Connect events](<58_Workspace_level_events_Partner_Con.md>)
59. [Workspace-level events - Databricks workspace access events](<59_Workspace_level_events_Databricks.md>)
60. [Account-level services - Account access control events](<60_Account_level_services_Account_acc.md>)
61. [Account-level services - Federation policy events](<61_Account_level_services_Federation.md>)
62. [Account-level services - Account-level authentication events](<62_Account_level_services_Account_lev.md>)
63. [Account-level services - Account-level user and group management events](<63_Account_level_services_Account_lev.md>)
64. [Account-level services - Account-level token and settings events](<64_Account_level_services_Account_lev.md>)
65. [Account-level services - Service principal credentials events](<65_Account_level_services_Service_pri.md>)
66. [Account-level services - Account provisioning events](<66_Account_level_services_Account_pro.md>)
67. [Account-level services - Billable usage events](<67_Account_level_services_Billable_us.md>)
68. [Account-level services - Budget events](<68_Account_level_services_Budget_even.md>)
69. [Account-level services - Serverless usage policy events](<69_Account_level_services_Serverless.md>)
70. [Account-level services - Tag policy events](<70_Account_level_services_Tag_policy.md>)
71. [Account-level services - Managed disaster recovery events](<71_Account_level_services_Managed_dis.md>)
72. [Account-level services - Pages events](<72_Account_level_services_Pages_event.md>)
73. [Account-level services - Unity Catalog events](<73_Account_level_services_Unity_Catal.md>)
74. [Account-level services - Lineage tracking events](<74_Account_level_services_Lineage_tra.md>)
75. [Account-level services - OpenSharing events](<75_Account_level_services_OpenSharing.md>)
76. [Account-level services - Clean Rooms events](<76_Account_level_services_Clean_Rooms.md>)
77. [Additional security monitoring events](<77_Additional_security_monitoring_eve.md>)
78. [Additional security monitoring events - File integrity monitoring events](<78_Additional_security_monitoring_eve.md>)
79. [Additional security monitoring events - Antivirus monitoring events](<79_Additional_security_monitoring_eve.md>)
80. [Additional security monitoring events - SQL table access events](<80_Additional_security_monitoring_eve.md>)
81. [Deprecated log events](<81_Deprecated_log_events.md>)
