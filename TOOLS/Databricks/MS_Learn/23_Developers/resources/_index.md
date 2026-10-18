---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources

**Learn page, split into 84 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) allows you to specify information about the Azure Databricks resources used by the bundle in the `resources` mapping in the bundle configuration. See [resources reference](<../reference_7081ff/08_resources.md#resources>).

This page provides configuration reference for all supported resource types for bundles and provides details and an example for each supported type. For additional examples, see [Bundle configuration examples](<../examples_aa3d9c/_index.md>).

The JSON schema for bundles that is used to validate YAML configuration is in the [Databricks CLI GitHub repository](https://github.com/databricks/cli/blob/main/bundle/schema/jsonschema.json).

Tip

To generate YAML for any existing resource, use the `databricks bundle generate` command. See [databricks bundle generate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#generate).

## Sections (read in order)

1. [Supported resources](<01_Supported_resources.md>)
2. [alert](<02_alert.md>)
3. [app](<03_app.md>)
4. [app - app.config](<04_app_app_config.md>)
5. [app - app.git\_repository](<05_app_app_git_repository.md>)
6. [app - app.git\_source](<06_app_app_git_source.md>)
7. [app - app.resources](<07_app_app_resources.md>)
8. [app - app.telemetry\_export\_destinations](<08_app_app_telemetry_export_destinati.md>)
9. [catalogs](<09_catalogs.md>)
10. [cluster](<10_cluster.md>)
11. [cluster - cluster.libraries](<11_cluster_cluster_libraries.md>)
12. [cluster - cluster.autoscale](<12_cluster_cluster_autoscale.md>)
13. [cluster - cluster.aws\_attributes](<13_cluster_cluster_aws_attributes.md>)
14. [cluster - cluster.azure\_attributes](<14_cluster_cluster_azure_attributes.md>)
15. [cluster - cluster.azure\_attributes.log\_analytics\_info](<15_cluster_cluster_azure_attributes_l.md>)
16. [cluster - cluster.gcp\_attributes](<16_cluster_cluster_gcp_attributes.md>)
17. [cluster - cluster.cluster\_log\_conf](<17_cluster_cluster_cluster_log_conf.md>)
18. [cluster - cluster.docker\_image](<18_cluster_cluster_docker_image.md>)
19. [cluster - cluster.init\_scripts](<19_cluster_cluster_init_scripts.md>)
20. [cluster - cluster.driver\_node\_type\_flexibility](<20_cluster_cluster_driver_node_type_f.md>)
21. [cluster - cluster.worker\_node\_type\_flexibility](<21_cluster_cluster_worker_node_type_f.md>)
22. [cluster - cluster.workload\_type](<22_cluster_cluster_workload_type.md>)
23. [cluster\_policy](<23_cluster_policy.md>)
24. [dashboard](<24_dashboard.md>)
25. [database\_catalog](<25_database_catalog.md>)
26. [database\_instance](<26_database_instance.md>)
27. [experiment](<27_experiment.md>)
28. [external\_location (Unity Catalog)](<28_external_location_Unity_Catalog.md>)
29. [genie\_space](<29_genie_space.md>)
30. [instance\_pool](<30_instance_pool.md>)
31. [instance\_pool - instance\_pool.aws\_attributes](<31_instance_pool_instance_pool_aws_at.md>)
32. [instance\_pool - instance\_pool.azure\_attributes](<32_instance_pool_instance_pool_azure.md>)
33. [instance\_pool - instance\_pool.disk\_spec](<33_instance_pool_instance_pool_disk_s.md>)
34. [instance\_pool - instance\_pool.gcp\_attributes](<34_instance_pool_instance_pool_gcp_at.md>)
35. [instance\_pool - instance\_pool.node\_type\_flexibility](<35_instance_pool_instance_pool_node_t.md>)
36. [instance\_pool - instance\_pool.preloaded\_docker\_images](<36_instance_pool_instance_pool_preloa.md>)
37. [job](<37_job.md>)
38. [job - job.continuous](<38_job_job_continuous.md>)
39. [job - job.deployment](<39_job_job_deployment.md>)
40. [job - job.email\_notifications](<40_job_job_email_notifications.md>)
41. [job - job.environment\_variables](<41_job_job_environment_variables.md>)
42. [job - job.environments](<42_job_job_environments.md>)
43. [job - job.git\_source](<43_job_job_git_source.md>)
44. [job - job.health](<44_job_job_health.md>)
45. [job - job.job\_clusters](<45_job_job_job_clusters.md>)
46. [job - job.notification\_settings](<46_job_job_notification_settings.md>)
47. [job - job.parameters](<47_job_job_parameters.md>)
48. [job - job.queue](<48_job_job_queue.md>)
49. [job - job.schedule](<49_job_job_schedule.md>)
50. [job - job.trigger](<50_job_job_trigger.md>)
51. [job - job.triggers](<51_job_job_triggers.md>)
52. [job - job.webhook\_notifications](<52_job_job_webhook_notifications.md>)
53. [job\_run](<53_job_run.md>)
54. [mcp\_service](<54_mcp_service.md>)
55. [model\_provider\_service](<55_model_provider_service.md>)
56. [model\_service](<56_model_service.md>)
57. [model\_serving\_endpoint](<57_model_serving_endpoint.md>)
58. [pipeline](<58_pipeline.md>)
59. [pipeline - pipeline.deployment](<59_pipeline_pipeline_deployment.md>)
60. [pipeline - pipeline.environment](<60_pipeline_pipeline_environment.md>)
61. [pipeline - pipeline.event\_log](<61_pipeline_pipeline_event_log.md>)
62. [pipeline - pipeline.filters](<62_pipeline_pipeline_filters.md>)
63. [pipeline - pipeline.ingestion\_definition](<63_pipeline_pipeline_ingestion_defini.md>)
64. [pipeline - pipeline.libraries](<64_pipeline_pipeline_libraries.md>)
65. [pipeline - pipeline.notifications](<65_pipeline_pipeline_notifications.md>)
66. [postgres\_branch](<66_postgres_branch.md>)
67. [postgres\_catalog](<67_postgres_catalog.md>)
68. [postgres\_database](<68_postgres_database.md>)
69. [postgres\_endpoint](<69_postgres_endpoint.md>)
70. [postgres\_project](<70_postgres_project.md>)
71. [postgres\_role](<71_postgres_role.md>)
72. [postgres\_snapshot\_schedule](<72_postgres_snapshot_schedule.md>)
73. [postgres\_synced\_table](<73_postgres_synced_table.md>)
74. [quality\_monitor (Unity Catalog)](<74_quality_monitor_Unity_Catalog.md>)
75. [registered\_model (Unity Catalog)](<75_registered_model_Unity_Catalog.md>)
76. [schema (Unity Catalog)](<76_schema_Unity_Catalog.md>)
77. [secret (Unity Catalog)](<77_secret_Unity_Catalog.md>)
78. [secret\_scope](<78_secret_scope.md>)
79. [sql\_warehouse](<79_sql_warehouse.md>)
80. [synced\_database\_table](<80_synced_database_table.md>)
81. [vector\_search\_endpoint](<81_vector_search_endpoint.md>)
82. [vector\_search\_index](<82_vector_search_index.md>)
83. [volume (Unity Catalog)](<83_volume_Unity_Catalog.md>)
84. [Common objects](<84_Common_objects.md>)
