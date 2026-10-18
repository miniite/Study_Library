---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
level: 4
type: "topic"
tools: ["Databricks"]
---

# Unity Catalog

[↑ Microsoft Learn: Azure Databricks](<../_index.md>)

<!-- explainer:start -->
> **Unity Catalog** - 104 Microsoft Learn pages on Azure Databricks. Overview/concept pages first, then tutorials, how-tos, reference.
<!-- explainer:end -->

| # | Note | Type | Parts |
|---|---|---|---|
| 1 | [Data governance with Unity Catalog](<data_governance.md>) | overview | 1 |
| 2 | [What is Unity Catalog?](<unity_catalog.md>) | overview | 1 |
| 3 | [Get started with Unity Catalog](<get_started.md>) | overview | 1 |
| 4 | [Attribute-based access control in Unity Catalog](<abac.md>) | overview | 1 |
| 5 | [Hive metastore table access control (legacy)](<table_acls.md>) | overview | 1 |
| 6 | [Governed tags](<governed_tags/_index.md>) | overview | 4 |
| 7 | [Tag propagation](<tag_propagation/_index.md>) | overview | 5 |
| 8 | [Data discovery in Unity Catalog](<data_discovery.md>) | overview | 1 |
| 9 | [Data quality monitoring](<data_quality_monitoring.md>) | overview | 1 |
| 10 | [Anomaly detection](<anomaly_detection/_index.md>) | overview | 10 |
| 11 | [Data profiling](<data_profiling/_index.md>) | overview | 4 |
| 12 | [Managed versus external assets in Unity Catalog](<managed_versus_external.md>) | concept-article | 1 |
| 13 | [Object storage lifecycle in Unity Catalog](<object_storage_lifecycle/_index.md>) | concept-article | 5 |
| 14 | [Access control in Unity Catalog](<access_control.md>) | concept-article | 1 |
| 15 | [Unity Catalog permissions model concepts](<permissions_concepts/_index.md>) | concept-article | 4 |
| 16 | [Access requests](<access_requests.md>) | concept-article | 1 |
| 17 | [Row filters and column masks](<filters_and_masks/_index.md>) | concept-article | 6 |
| 18 | [Core concepts for attribute-based access control (ABAC)](<core_concepts/_index.md>) | concept-article | 11 |
| 19 | [Row filter and column mask policy evaluation and runtime behavior](<policy_evaluation/_index.md>) | concept-article | 5 |
| 20 | [Service policies for AI securables](<service_policies/_index.md>) | concept-article | 9 |
| 21 | [Best practices for ABAC policies](<best_practices.md>) | concept-article | 1 |
| 22 | [Performance considerations for row filter and column mask policies](<performance/_index.md>) | concept-article | 8 |
| 23 | [When to use ABAC vs table-level row filters and column masks](<abac_vs_rls_cm.md>) | concept-article | 1 |
| 24 | [Time travel with ABAC policies](<time_travel.md>) | concept-article | 1 |
| 25 | [What is the ANY FILE securable?](<any_file.md>) | concept-article | 1 |
| 26 | [Use level of detail (LOD) expressions in metric views](<level_of_detail/_index.md>) | concept-article | 3 |
| 27 | [Agent metadata in metric views](<agent_metadata/_index.md>) | concept-article | 4 |
| 28 | [Tutorial: Configure ABAC](<tutorial/_index.md>) | tutorial | 6 |
| 29 | [Tutorial: Configure ABAC with SQL](<tutorial_sql/_index.md>) | tutorial | 4 |
| 30 | [Secure new tables by default with control tags](<secure_by_default/_index.md>) | tutorial | 5 |
| 31 | [Use mapping tables for dynamic access control](<mapping_tables/_index.md>) | tutorial | 8 |
| 32 | [Implement multi-domain column masking with sensitivity tiers](<multi_domain/_index.md>) | tutorial | 9 |
| 33 | [Tutorial: build a metric view with joins and data modeling](<tpch_example/_index.md>) | tutorial | 9 |
| 34 | [Unity Catalog setup guide](<setup_uc/_index.md>) | get-started | 8 |
| 35 | [Manage Unity Catalog metastores](<manage_metastore/_index.md>) | how-to | 4 |
| 36 | [Upgrade an Azure Databricks workspace to Unity Catalog](<upgrade/_index.md>) | how-to | 9 |
| 37 | [Migrate your account to UC-only workspaces](<uc_only_migration.md>) | how-to | 1 |
| 38 | [Create a Unity Catalog metastore](<create_metastore/_index.md>) | how-to | 4 |
| 39 | [Enable a workspace for Unity Catalog](<enable_workspaces.md>) | how-to | 1 |
| 40 | [Upgrade Hive tables and views to Unity Catalog](<migrate/_index.md>) | how-to | 7 |
| 41 | [Use the UCX utilities to upgrade your workspace to Unity Catalog](<ucx/_index.md>) | how-to | 6 |
| 42 | [Disable access to the Hive metastore used by your Azure Databricks workspace](<disable_hms.md>) | how-to | 1 |
| 43 | [Work with the legacy Hive metastore alongside Unity Catalog](<hive_metastore/_index.md>) | how-to | 5 |
| 44 | [AI governance guide](<ai_governance.md>) | get-started | 1 |
| 45 | [Manage privileges in Unity Catalog](<manage_privileges/_index.md>) | how-to | 3 |
| 46 | [Configure access request destinations](<access_request_destinations.md>) | how-to | 1 |
| 47 | [Workspace-catalog binding](<workspace_catalog_binding.md>) | how-to | 1 |
| 48 | [Manually apply row filters and column masks](<manually_apply/_index.md>) | how-to | 7 |
| 49 | [Create and manage row filter and column mask policies](<policies/_index.md>) | how-to | 10 |
| 50 | [Create and attach a service policy](<create_service_policy/_index.md>) | how-to | 8 |
| 51 | [Service policy examples](<policy_examples/_index.md>) | how-to | 4 |
| 52 | [Detect sensitive data with a service policy](<detect_sensitive_data/_index.md>) | how-to | 5 |
| 53 | [Enforce a partner guardrail with an external service policy](<external_policies/_index.md>) | how-to | 8 |
| 54 | [Metastore-level ABAC policies (Beta)](<metastore_policies/_index.md>) | how-to | 5 |
| 55 | [ABAC GRANT policies](<grant_policies/_index.md>) | how-to | 9 |
| 56 | [ABAC DENY policies (Beta)](<deny_policies/_index.md>) | how-to | 8 |
| 57 | [OpenSharing and ABAC](<opensharing.md>) | how-to | 1 |
| 58 | [Common patterns for row filtering and column masking](<common_patterns/_index.md>) | how-to | 8 |
| 59 | [Enable Hive metastore table access control on a cluster (legacy)](<table_acl.md>) | how-to | 1 |
| 60 | [Create and manage governed tags](<manage_governed_tags.md>) | how-to | 1 |
| 61 | [Manage permissions on governed tags](<manage_permissions.md>) | how-to | 1 |
| 62 | [Automate tag assignment](<automate_tag_assignment/_index.md>) | how-to | 4 |
| 63 | [Unity Catalog semantics](<uc_semantics.md>) | landing-page | 1 |
| 64 | [Unity Catalog metric views](<metric_views.md>) | landing-page | 1 |
| 65 | [Create a metric view](<create/_index.md>) | how-to | 4 |
| 66 | [Query metric views](<query.md>) | how-to | 1 |
| 67 | [Use parameters with metric views](<use_parameters.md>) | how-to | 1 |
| 68 | [Use metric views with external BI tools](<bi_tools.md>) | how-to | 1 |
| 69 | [Manage metric views](<manage.md>) | how-to | 1 |
| 70 | [Model metric views](<basic_modeling/_index.md>) | how-to | 6 |
| 71 | [Joins in metric views](<joins/_index.md>) | feature-guide | 4 |
| 72 | [Advanced techniques for metric views](<advanced_techniques/_index.md>) | feature-guide | 14 |
| 73 | [Materialization for metric views](<materialization/_index.md>) | feature-guide | 7 |
| 74 | [Choose a materialization type for metric views](<choose_materialization_type.md>) | feature-guide | 1 |
| 75 | [Metric view feature availability](<feature_availability.md>) | feature-availability | 1 |
| 76 | [Domains and subdomains](<domains/_index.md>) | how-to | 8 |
| 77 | [Pages](<pages/_index.md>) | how-to | 6 |
| 78 | [Flag data as certified or deprecated](<certify_deprecate_data.md>) | how-to | 1 |
| 79 | [Lineage in Unity Catalog](<data_lineage/_index.md>) | how-to | 5 |
| 80 | [External lineage](<external_lineage/_index.md>) | how-to | 2 |
| 81 | [Data Classification](<data_classification/_index.md>) | how-to | 6 |
| 82 | [Custom classifiers](<data_classification_custom_classifiers/_index.md>) | how-to | 4 |
| 83 | [Alerts for anomaly detection](<alerts.md>) | how-to | 1 |
| 84 | [Create a profile using the Databricks UI](<create_monitor_ui.md>) | how-to | 1 |
| 85 | [Create a data profile using the API](<create_monitor_api/_index.md>) | how-to | 4 |
| 86 | [Profile alerts](<monitor_alerts.md>) | how-to | 1 |
| 87 | [Use custom metrics with data profiling](<custom_metrics.md>) | how-to | 1 |
| 88 | [Monitor fairness and bias for classification models](<fairness_bias.md>) | how-to | 1 |
| 89 | [View data quality monitoring expenses](<expense.md>) | how-to | 1 |
| 90 | [Unity Catalog best practices](<best_practices_4be761/_index.md>) | best-practice | 11 |
| 91 | [Unity Catalog securable objects reference](<securable_objects/_index.md>) | reference | 15 |
| 92 | [Unity Catalog requirements and limitations](<requirements.md>) | reference | 1 |
| 93 | [Update jobs when you upgrade legacy workspaces to Unity Catalog](<jobs_update.md>) | reference | 1 |
| 94 | [Unity Catalog privileges reference](<privileges_reference/_index.md>) | reference | 57 |
| 95 | [Fine-grained DML privileges](<fine_grained_dml_privileges.md>) | reference | 1 |
| 96 | [Admin privileges in Unity Catalog](<admin_privileges/_index.md>) | reference | 4 |
| 97 | [Service policy function reference](<policy_function_reference.md>) | reference | 1 |
| 98 | [Requirements, quotas, and limitations for row filter and column mask policies](<requirements_2c7fc2/_index.md>) | reference | 2 |
| 99 | [Hive metastore privileges and securable objects (legacy)](<object_privileges/_index.md>) | reference | 4 |
| 100 | [Metric view YAML syntax reference](<yaml_reference/_index.md>) | reference | 12 |
| 101 | [Supported classification tags](<data_classification_tags/_index.md>) | reference | 14 |
| 102 | [Review anomaly detection logged results](<results.md>) | reference | 1 |
| 103 | [Data profiling metric tables](<monitor_output/_index.md>) | reference | 2 |
| 104 | [Data profiling dashboard](<monitor_dashboard.md>) | reference | 1 |
