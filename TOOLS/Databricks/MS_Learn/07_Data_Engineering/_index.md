---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
level: 4
type: "topic"
tools: ["Databricks"]
---

# Data Engineering

[↑ Microsoft Learn: Azure Databricks](<../_index.md>)

<!-- explainer:start -->
> **Data Engineering** - 216 Microsoft Learn pages on Azure Databricks. Overview/concept pages first, then tutorials, how-tos, reference.
<!-- explainer:end -->

| # | Note | Type | Parts |
|---|---|---|---|
| 1 | [Data engineering with Databricks](<data_engineering.md>) | overview | 1 |
| 2 | [Pipeline developer reference](<developer.md>) | overview | 1 |
| 3 | [Lakeflow pipelines Python language reference](<python_ref.md>) | overview | 1 |
| 4 | [Pipeline SQL language reference](<sql_ref.md>) | overview | 1 |
| 5 | [Develop pipeline code in your local development environment](<develop_locally.md>) | overview | 1 |
| 6 | [Create pipelines with sdp-meta](<sdp_meta.md>) | overview | 1 |
| 7 | [Lakeflow Jobs](<jobs.md>) | overview | 1 |
| 8 | [Procedural vs. declarative data processing in Azure Databricks](<procedural_vs_declarative.md>) | concept-article | 1 |
| 9 | [Choose an ETL approach on Azure Databricks](<choose_etl_approach.md>) | concept-article | 1 |
| 10 | [Batch vs. streaming data processing in Azure Databricks](<batch_vs_streaming.md>) | concept-article | 1 |
| 11 | [Tables and views in Azure Databricks](<tables_views.md>) | concept-article | 1 |
| 12 | [Schema evolution in Azure Databricks](<schema_evolution/_index.md>) | concept-article | 6 |
| 13 | [Change data capture and snapshots](<what_is_cdc/_index.md>) | concept-article | 7 |
| 14 | [Work with joins on Azure Databricks](<join.md>) | concept-article | 1 |
| 15 | [Aggregate data on Azure Databricks](<aggregation.md>) | concept-article | 1 |
| 16 | [Pipeline concepts](<concepts_e7919d/_index.md>) | concept-article | 2 |
| 17 | [Apache Spark Declarative Pipelines](<spark_declarative_pipelines.md>) | concept-article | 1 |
| 18 | [What are pipelines?](<pipelines.md>) | concept-article | 1 |
| 19 | [Load and process data incrementally with Lakeflow pipeline flows](<flows.md>) | concept-article | 1 |
| 20 | [Streaming tables](<streaming_tables.md>) | concept-article | 1 |
| 21 | [Materialized views](<materialized_views.md>) | concept-article | 1 |
| 22 | [Standalone pipelines vs. Lakeflow pipelines](<standalone_pipelines.md>) | concept-article | 1 |
| 23 | [Serverless vs. classic compute for pipelines](<serverless_vs_classic_compute.md>) | concept-article | 1 |
| 24 | [How do pipelines refresh?](<refresh.md>) | concept-article | 1 |
| 25 | [Triggered vs. continuous pipeline mode](<pipeline_mode.md>) | concept-article | 1 |
| 26 | [Sinks in Lakeflow pipelines](<sinks.md>) | concept-article | 1 |
| 27 | [What happened to Delta Live Tables (DLT)?](<where_is_dlt.md>) | concept-article | 1 |
| 28 | [Tutorial: Create your first pipeline using the Lakeflow Pipelines Editor](<tutorial_get_started.md>) | concept-article | 1 |
| 29 | [How to use Spark Declarative Pipelines on Lakeflow](<how_to_use_pipelines.md>) | concept-article | 1 |
| 30 | [Use Genie Code for pipeline development](<de_agent/_index.md>) | concept-article | 4 |
| 31 | [Infer and evolve the schema using from_json in pipelines](<from_json_schema_evolution/_index.md>) | concept-article | 9 |
| 32 | [Full refresh for streaming tables](<full_refresh_st.md>) | concept-article | 1 |
| 33 | [Access materialized views and streaming tables using external systems](<external_access.md>) | concept-article | 1 |
| 34 | [Run a pipeline update](<updates/_index.md>) | concept-article | 7 |
| 35 | [Use ALTER statements with pipeline datasets](<using_alter_sql.md>) | concept-article | 1 |
| 36 | [LIVE schema (legacy)](<live_schema.md>) | concept-article | 1 |
| 37 | [Pipeline event log](<monitor_event_logs/_index.md>) | concept-article | 12 |
| 38 | [Choose between SQL and Python](<sql_vs_python.md>) | concept-article | 1 |
| 39 | [Develop pipeline code with Python](<python_dev/_index.md>) | concept-article | 5 |
| 40 | [Develop Lakeflow pipelines code with SQL](<sql_dev/_index.md>) | concept-article | 4 |
| 41 | [Tutorial: Create multiple flows with different parameters](<ldp_metaprogramming.md>) | concept-article | 1 |
| 42 | [Best practices for Lakeflow pipelines](<best_practices/_index.md>) | concept-article | 12 |
| 43 | [Dimensional modeling in Lakeflow pipelines](<dimensional_modeling.md>) | concept-article | 1 |
| 44 | [Processing guarantees in Lakeflow pipelines](<processing_guarantees/_index.md>) | concept-article | 3 |
| 45 | [Organize datasets across Lakeflow pipelines](<organize_datasets.md>) | concept-article | 1 |
| 46 | [Production readiness for Lakeflow pipelines](<production_readiness.md>) | concept-article | 1 |
| 47 | [Pipeline limitations](<limitations.md>) | concept-article | 1 |
| 48 | [What is Lakeflow Designer?](<what_is_lakeflow_designer.md>) | concept-article | 1 |
| 49 | [Disabled tasks in Lakeflow Jobs](<disabled_tasks.md>) | concept-article | 1 |
| 50 | [Manage identities, permissions, and privileges for Lakeflow Jobs](<privileges_e21d18/_index.md>) | concept-article | 5 |
| 51 | [Parameterize jobs](<parameters_60d125.md>) | concept-article | 1 |
| 52 | [Configure job parameters](<job_parameters.md>) | concept-article | 1 |
| 53 | [Configure task parameters](<task_parameters.md>) | concept-article | 1 |
| 54 | [Data modeling](<data_modeling.md>) | concept-article | 1 |
| 55 | [Clean and validate data with batch or stream processing](<validate.md>) | concept-article | 1 |
| 56 | [Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect](<observability_best_practices/_index.md>) | concept-article | 5 |
| 57 | [Tutorial: Build an ETL pipeline using change data capture](<tutorial_pipelines/_index.md>) | tutorial | 10 |
| 58 | [Tutorial: Build a geospatial pipeline with native spatial types](<tutorial_spatial_pipelines/_index.md>) | tutorial | 8 |
| 59 | [Tutorial: Build a file-processing pipeline with the FILE type](<tutorial_file_pipelines/_index.md>) | tutorial | 3 |
| 60 | [Create a source-controlled pipeline](<source_controlled/_index.md>) | tutorial | 3 |
| 61 | [Convert a pipeline into a bundle project](<convert_to_dab/_index.md>) | tutorial | 7 |
| 62 | [Tutorial: Compound interest calculator operator](<tutorial_compound_interest_udf.md>) | tutorial | 1 |
| 63 | [Tutorial: K-means clustering](<tutorial_kmeans_clustering_udtf/_index.md>) | tutorial | 4 |
| 64 | [Tutorial: Send Slack message](<tutorial_send_slack_message_sql_udf.md>) | tutorial | 1 |
| 65 | [Tutorial: All UI widgets demo](<tutorial_all_ui_widgets/_index.md>) | tutorial | 4 |
| 66 | [Tutorial: Gmail email sender operator](<tutorial_gmail_email_sender/_index.md>) | tutorial | 4 |
| 67 | [Create your first workflow with Lakeflow Jobs](<jobs_quickstart.md>) | tutorial | 1 |
| 68 | [Set up a recurring query with backfill support using Lakeflow Jobs](<create_recurring_job/_index.md>) | tutorial | 3 |
| 69 | [Use a control table to drive a For each job](<foreach_sql_lookup_tutorial/_index.md>) | tutorial | 6 |
| 70 | [Copy multiple tables incrementally with a For each task](<foreach_watermark_tutorial/_index.md>) | tutorial | 7 |
| 71 | [Use dbt transformations in Lakeflow Jobs](<use_dbt_in_workflows/_index.md>) | tutorial | 6 |
| 72 | [Use a Python wheel file in Lakeflow Jobs](<use_python_wheels_in_workflows.md>) | tutorial | 1 |
| 73 | [Create and run JARs on serverless compute](<use_jars_in_workflows/_index.md>) | tutorial | 4 |
| 74 | [Run a job with a Microsoft Entra ID service principal](<run_jobs_with_service_principals/_index.md>) | tutorial | 5 |
| 75 | [Orchestrate Lakeflow Jobs with Apache Airflow](<use_airflow_with_jobs/_index.md>) | tutorial | 6 |
| 76 | [Data engineering concepts](<concepts.md>) | landing-page | 1 |
| 77 | [Upsert into a Delta Lake table using merge](<merge/_index.md>) | how-to | 7 |
| 78 | [Selectively overwrite data with Delta Lake](<selective_overwrite/_index.md>) | how-to | 3 |
| 79 | [Spark Declarative Pipelines on Lakeflow](<ldp.md>) | landing-page | 1 |
| 80 | [Lakeflow pipelines tutorials](<tutorials.md>) | landing-page | 1 |
| 81 | [Build pipelines](<build_pipelines.md>) | landing-page | 1 |
| 82 | [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<multi_file_editor/_index.md>) | how-to | 13 |
| 83 | [Develop and debug pipelines with a notebook (legacy)](<notebook_devex.md>) | how-to | 1 |
| 84 | [Manage identities, permissions, and privileges for pipelines](<privileges.md>) | how-to | 1 |
| 85 | [Load data in pipelines](<load/_index.md>) | how-to | 9 |
| 86 | [Ingest data from an API in pipelines](<api_ingestion/_index.md>) | how-to | 4 |
| 87 | [Use Azure Event Hubs as a pipeline data source](<event_hubs.md>) | how-to | 1 |
| 88 | [The AUTO CDC APIs: Simplify change data capture with pipelines](<cdc/_index.md>) | how-to | 7 |
| 89 | [Advanced AUTO CDC topics](<cdc_advanced/_index.md>) | how-to | 6 |
| 90 | [Replicate an external RDBMS table using AUTO CDC](<database_replication.md>) | how-to | 1 |
| 91 | [Batch processing with REPLACE WHERE flows](<flows_replace_where/_index.md>) | how-to | 4 |
| 92 | [Partial snapshot replacement with REPLACE USING flows](<flows_replace_using/_index.md>) | how-to | 4 |
| 93 | [Backfilling historical data with pipelines](<flows_backfill/_index.md>) | how-to | 3 |
| 94 | [Order pipeline flow execution with depends_on](<flows_depends_on/_index.md>) | how-to | 3 |
| 95 | [Transform data with pipelines](<transform/_index.md>) | how-to | 4 |
| 96 | [Optimize stateful processing with watermarks](<stateful_processing/_index.md>) | how-to | 6 |
| 97 | [Rewind and replay a pipeline](<rewind/_index.md>) | how-to | 5 |
| 98 | [Incremental refresh for materialized views](<incremental_refresh/_index.md>) | feature-guide | 8 |
| 99 | [Manage data quality with pipeline expectations](<expectations/_index.md>) | how-to | 5 |
| 100 | [Expectation recommendations and advanced patterns](<expectation_patterns/_index.md>) | how-to | 7 |
| 101 | [Use sinks in pipelines](<ldp_sinks.md>) | how-to | 1 |
| 102 | [Use ForEachBatch to write to arbitrary data sinks in pipelines](<for_each_batch/_index.md>) | how-to | 4 |
| 103 | [Use flows in Lakeflow pipelines](<flow_examples/_index.md>) | how-to | 6 |
| 104 | [Prepare your data for GDPR compliance](<gdpr/_index.md>) | how-to | 5 |
| 105 | [Configure pipelines](<configure_pipeline/_index.md>) | how-to | 4 |
| 106 | [Use real-time mode in Lakeflow pipelines](<real_time/_index.md>) | how-to | 4 |
| 107 | [Run pipelines in a workflow](<workflows.md>) | how-to | 1 |
| 108 | [Manage updates for continuous pipelines](<maintenance_windows.md>) | how-to | 1 |
| 109 | [Configure a serverless pipeline](<serverless.md>) | how-to | 1 |
| 110 | [Configure classic compute for pipelines](<configure_compute.md>) | how-to | 1 |
| 111 | [Optimize Lakeflow pipeline cluster utilization with autoscaling](<auto_scaling.md>) | how-to | 1 |
| 112 | [Set the target catalog and schema](<target_schema.md>) | how-to | 1 |
| 113 | [Use Unity Catalog with pipelines](<unity_catalog/_index.md>) | how-to | 9 |
| 114 | [Use Lakeflow pipelines with legacy Hive metastore](<hive_metastore.md>) | how-to | 1 |
| 115 | [Create a Unity Catalog pipeline by cloning a Hive metastore pipeline](<clone_hms_to_uc/_index.md>) | how-to | 4 |
| 116 | [Use parameters with pipelines](<parameters/_index.md>) | how-to | 6 |
| 117 | [Update a streaming table schema with ALTER TABLE](<streaming_table_schema_evolution/_index.md>) | how-to | 5 |
| 118 | [Move tables between pipelines](<move_table/_index.md>) | how-to | 3 |
| 119 | [Enable the default publishing mode in a pipeline](<migrate_to_dpm.md>) | upgrade-and-migration-article | 1 |
| 120 | [Monitor pipelines](<observability.md>) | landing-page | 1 |
| 121 | [Monitor pipelines in the UI](<monitoring_ui/_index.md>) | how-to | 3 |
| 122 | [Monitor and query events](<monitor_and_query_events.md>) | how-to | 1 |
| 123 | [Access query history for pipelines](<query_history.md>) | how-to | 1 |
| 124 | [Define custom monitoring of pipelines with event hooks](<event_hooks.md>) | how-to | 1 |
| 125 | [Recover a pipeline from streaming checkpoint failure](<recover_streaming/_index.md>) | how-to | 4 |
| 126 | [Fix high initialization times in pipelines](<fix_high_init.md>) | troubleshooting | 1 |
| 127 | [Manage Python dependencies for pipelines](<external_dependencies.md>) | how-to | 1 |
| 128 | [Configure environment versions for pipelines](<environment_versions.md>) | how-to | 1 |
| 129 | [Import Python modules from Git folders or workspace files](<import_workspace_files.md>) | how-to | 1 |
| 130 | [Unit testing for pipelines](<unit_testing/_index.md>) | how-to | 8 |
| 131 | [Lakeflow Designer](<designer.md>) | landing-page | 1 |
| 132 | [Create a visual data prep in Lakeflow Designer](<build_transformation/_index.md>) | how-to | 8 |
| 133 | [Move a visual data prep file to production](<production.md>) | how-to | 1 |
| 134 | [Ingest data into Lakeflow Designer](<ingest_data.md>) | how-to | 1 |
| 135 | [User-defined operators in Lakeflow Designer](<user_operators/_index.md>) | how-to | 9 |
| 136 | [Configure and edit Lakeflow Jobs](<configure_job/_index.md>) | how-to | 5 |
| 137 | [Automate jobs with schedules and triggers](<triggers.md>) | how-to | 1 |
| 138 | [Trigger a single job run](<run_now.md>) | how-to | 1 |
| 139 | [Run jobs on a schedule](<scheduled.md>) | how-to | 1 |
| 140 | [Trigger jobs when source tables are updated](<trigger_table_update/_index.md>) | how-to | 5 |
| 141 | [Trigger jobs when new files arrive](<file_arrival_triggers/_index.md>) | how-to | 6 |
| 142 | [Trigger jobs when models are updated](<model_update_triggers/_index.md>) | how-to | 5 |
| 143 | [Run jobs continuously](<continuous.md>) | how-to | 1 |
| 144 | [Control the flow of tasks within Lakeflow Jobs](<control_flow.md>) | how-to | 1 |
| 145 | [Configure compute for jobs](<compute.md>) | how-to | 1 |
| 146 | [Run your Lakeflow Jobs with serverless compute for workflows](<run_serverless_jobs/_index.md>) | how-to | 4 |
| 147 | [Configure classic compute for Lakeflow Jobs](<run_classic_jobs.md>) | best-practice | 1 |
| 148 | [Configure environment variables for serverless jobs](<environment_variables/_index.md>) | how-to | 4 |
| 149 | [Use Git with Lakeflow Jobs](<git/_index.md>) | how-to | 2 |
| 150 | [Jobs with a large number of tasks](<large_jobs.md>) | how-to | 1 |
| 151 | [Backfill jobs](<backfill_jobs.md>) | how-to | 1 |
| 152 | [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>) | how-to | 4 |
| 153 | [Notebook task for jobs](<notebook.md>) | how-to | 1 |
| 154 | [Clean Room notebook task for jobs](<clean_room_notebook.md>) | how-to | 1 |
| 155 | [Python script task for jobs](<python_script.md>) | how-to | 1 |
| 156 | [Python wheel task for jobs](<python_wheel.md>) | how-to | 1 |
| 157 | [SQL task for jobs](<sql.md>) | how-to | 1 |
| 158 | [Pipeline task for jobs](<pipeline/_index.md>) | how-to | 3 |
| 159 | [SQL alert task for jobs](<alert.md>) | how-to | 1 |
| 160 | [Dashboard task for jobs](<dashboard.md>) | how-to | 1 |
| 161 | [Power BI task for jobs](<powerbi/_index.md>) | how-to | 2 |
| 162 | [dbt task for jobs](<dbt.md>) | how-to | 1 |
| 163 | [dbt platform task for jobs](<dbt_platform.md>) | how-to | 1 |
| 164 | [JAR task for jobs](<jar.md>) | how-to | 1 |
| 165 | [Create an Azure Databricks compatible JAR](<jar_create/_index.md>) | how-to | 4 |
| 166 | [Spark Submit task deprecation notice and migration guide](<spark_submit/_index.md>) | upgrade-and-migration-article | 3 |
| 167 | [Spark Submit (legacy, deprecated, removal planned for mid-2026)](<spark_submit_legacy.md>) | archived | 1 |
| 168 | [Run Job task for jobs](<run_job.md>) | how-to | 1 |
| 169 | [Genie Code task for jobs](<genie_code.md>) | how-to | 1 |
| 170 | [Add branching logic to a job with the If/else task](<if_else.md>) | how-to | 1 |
| 171 | [Use a For each task to run another task in a loop](<for_each.md>) | how-to | 1 |
| 172 | [Use a lookup table for large parameter arrays in a For each task](<for_each_lookup_example.md>) | how-to | 1 |
| 173 | [Configure task dependencies](<run_if.md>) | how-to | 1 |
| 174 | [Monitor Lakeflow Jobs](<monitor/_index.md>) | how-to | 7 |
| 175 | [Diagnose Lakeflow Jobs performance](<diagnose_job_performance/_index.md>) | how-to | 3 |
| 176 | [Add notifications on a job](<notifications.md>) | how-to | 1 |
| 177 | [Troubleshoot and repair job failures](<repair_job_failures.md>) | how-to | 1 |
| 178 | [Use task values to pass information between tasks](<task_values.md>) | how-to | 1 |
| 179 | [Access parameter values from a task](<parameter_use.md>) | how-to | 1 |
| 180 | [Automate job creation and management](<automate/_index.md>) | how-to | 5 |
| 181 | [Data engineering best practices](<best_practices_5fad8f.md>) | landing-page | 1 |
| 182 | [Optimize join performance in Azure Databricks](<optimize_joins.md>) | best-practice | 1 |
| 183 | [Configure RocksDB state store on Azure Databricks](<rocksdb_state_store.md>) | how-to | 1 |
| 184 | [Asynchronous state checkpointing for stateful queries](<async_checkpointing.md>) | how-to | 1 |
| 185 | [Asynchronous progress tracking](<async_progress_checking.md>) | how-to | 1 |
| 186 | [Production considerations for Structured Streaming](<production_5d6866/_index.md>) | best-practice | 4 |
| 187 | [Run multiple Structured Streaming queries on the same cluster](<multiple_streams.md>) | best-practice | 1 |
| 188 | [Fan-in and fan-out architecture in Lakeflow pipelines](<fan_in_fan_out/_index.md>) | best-practice | 3 |
| 189 | [Pipeline properties reference](<properties/_index.md>) | reference | 5 |
| 190 | [Pipeline event log schema](<monitor_event_log_schema/_index.md>) | reference | 17 |
| 191 | [Functions to define datasets](<definition_function.md>) | reference | 1 |
| 192 | [append_flow](<ldp_python_ref_append_flow.md>) | reference | 1 |
| 193 | [create_auto_cdc_flow](<ldp_python_ref_apply_changes/_index.md>) | reference | 3 |
| 194 | [create_auto_cdc_from_snapshot_flow](<ldp_python_ref_apply_changes_from_snapshot.md>) | reference | 1 |
| 195 | [create_sink](<ldp_python_ref_sink.md>) | reference | 1 |
| 196 | [create_streaming_table](<ldp_python_ref_streaming_table.md>) | reference | 1 |
| 197 | [create_table](<ldp_python_ref_create_table.md>) | reference | 1 |
| 198 | [Expectations](<ldp_python_ref_expectations.md>) | reference | 1 |
| 199 | [foreach_batch_sink](<ldp_python_ref_foreach_batch_sink.md>) | reference | 1 |
| 200 | [materialized_view](<ldp_python_ref_materialized_view.md>) | reference | 1 |
| 201 | [replace_flow](<ldp_python_ref_replace_flow.md>) | reference | 1 |
| 202 | [table](<ldp_python_ref_table.md>) | reference | 1 |
| 203 | [temporary_view](<ldp_python_ref_view.md>) | reference | 1 |
| 204 | [update_flow](<ldp_python_ref_update_flow.md>) | reference | 1 |
| 205 | [AUTO CDC INTO (pipelines)](<ldp_sql_ref_apply_changes_into/_index.md>) | reference | 3 |
| 206 | [CREATE FLOW (pipelines)](<ldp_sql_ref_create_flow/_index.md>) | reference | 2 |
| 207 | [CREATE MATERIALIZED VIEW (pipelines)](<ldp_sql_ref_create_materialized_view/_index.md>) | reference | 4 |
| 208 | [REFRESH POLICY clause (pipelines)](<ldp_sql_ref_create_materialized_view_refresh.md>) | reference | 1 |
| 209 | [CREATE STREAMING TABLE (pipelines)](<ldp_sql_ref_create_streaming_table/_index.md>) | reference | 4 |
| 210 | [CREATE TABLE ... FLOW (pipelines)](<ldp_sql_ref_create_table_flow.md>) | reference | 1 |
| 211 | [CREATE TEMPORARY VIEW (pipelines)](<ldp_sql_ref_create_temporary_view.md>) | reference | 1 |
| 212 | [CREATE VIEW (pipelines)](<ldp_sql_ref_create_view.md>) | reference | 1 |
| 213 | [Environment version compatibility](<environment_version_compatibility/_index.md>) | reference | 4 |
| 214 | [Built-in operators in Lakeflow Designer](<built_in_operators/_index.md>) | reference | 16 |
| 215 | [User-defined operator YAML reference](<operators_yaml_ref/_index.md>) | reference | 10 |
| 216 | [Dynamic value references](<dynamic_value_references/_index.md>) | reference | 5 |
