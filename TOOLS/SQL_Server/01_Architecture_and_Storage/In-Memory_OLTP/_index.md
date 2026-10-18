---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
level: 3
type: "topic"
tools: ["SQL_Server"]
---

# In-Memory OLTP

[↑ 01 Architecture and Storage](<../_index.md>)

<!-- explainer:start -->
> **In-Memory OLTP** - 69 Microsoft Learn pages, placed beside the related lessons in 01 Architecture and Storage. Overview/concept pages first, then tutorials, how-tos, reference.
<!-- explainer:end -->

| # | Note | Type | Parts |
|---|---|---|---|
| 1 | [In-Memory OLTP overview and usage scenarios](<overview_and_usage_scenarios/_index.md>) | concept-article | 4 |
| 2 | [Introduction to Memory-Optimized Tables](<introduction_to_memory_optimized_tables/_index.md>) | concept-article | 3 |
| 3 | [Hardware considerations for In-Memory OLTP in SQL Server](<blog_hardware_in_memory_oltp.md>) | concept-article | 1 |
| 4 | [Comparing Disk-Based Table Storage to Memory-Optimized Table Storage](<comparing_disk_based_table_storage_to_memory.md>) | concept-article | 1 |
| 5 | [Memory Optimization Advisor](<memory_optimization_advisor.md>) | concept-article | 1 |
| 6 | [Native Compilation Advisor](<native_compilation_advisor.md>) | concept-article | 1 |
| 7 | [Configuring Storage for Memory-Optimized Tables](<configuring_storage_for_memory_optimized_tabl.md>) | concept-article | 1 |
| 8 | [Migrating Triggers](<migrating_triggers.md>) | concept-article | 1 |
| 9 | [Natively Compiled Stored Procedures and Execution Set Options](<natively_compiled_stored_procedures_and_execu.md>) | concept-article | 1 |
| 10 | [Native compilation of tables and stored procedures](<native_compilation_of_tables_and_stored_proce/_index.md>) | concept-article | 4 |
| 11 | [Atomic Blocks in Native Procedures](<atomic_blocks_in_native_procedures.md>) | concept-article | 1 |
| 12 | [Scalar User-Defined Functions for In-Memory OLTP](<scalar_user_defined_functions_for_in_memory_o.md>) | concept-article | 1 |
| 13 | [Accessing Memory-Optimized Tables Using Interpreted Transact-SQL](<accessing_memory_optimized_tables_using_inter.md>) | concept-article | 1 |
| 14 | [The memory-optimized filegroup](<the_memory_optimized_filegroup.md>) | concept-article | 1 |
| 15 | [Memory-optimized container and filegroup removal](<memory_optimized_container_filegroup_removal.md>) | concept-article | 1 |
| 16 | [Backing Up a Database with Memory-Optimized Tables](<backing_up_a_database_with_memory_optimized_t.md>) | concept-article | 1 |
| 17 | [Checkpoint Operation for Memory-Optimized Tables](<checkpoint_operation_for_memory_optimized_tab.md>) | concept-article | 1 |
| 18 | [High Availability Support for In-Memory OLTP databases](<high_availability_support_for_in_memory_oltp.md>) | concept-article | 1 |
| 19 | [Scalability](<scalability.md>) | concept-article | 1 |
| 20 | [Implementing IDENTITY in a Memory-Optimized Table](<implementing_identity_in_a_memory_optimized_t.md>) | concept-article | 1 |
| 21 | [SQL Server In-Memory OLTP internals](<sql_server_in_memory_oltp_internals_download.md>) | concept-article | 1 |
| 22 | [Create and manage storage for memory-optimized objects](<creating_and_managing_storage_for_memory_opti.md>) | concept-article | 1 |
| 23 | [Durability for memory-optimized tables](<durability_for_memory_optimized_tables/_index.md>) | concept-article | 5 |
| 24 | [In-Memory OLTP Garbage Collection](<in_memory_oltp_garbage_collection.md>) | concept-article | 1 |
| 25 | [Transact-SQL Support for In-Memory OLTP](<transact_sql_support_for_in_memory_oltp.md>) | concept-article | 1 |
| 26 | [Supported Features for Natively Compiled T-SQL Modules](<supported_features_for_natively_compiled_t_sq/_index.md>) | concept-article | 4 |
| 27 | [Supported DDL for Natively Compiled T-SQL modules](<supported_ddl_for_natively_compiled_t_sql_mod.md>) | concept-article | 1 |
| 28 | [Defining Durability for Memory-Optimized Objects](<defining_durability_for_memory_optimized_obje.md>) | concept-article | 1 |
| 29 | [SQL Server Integration Services Support for In-Memory OLTP](<sql_server_integration_services_support_for_i.md>) | concept-article | 1 |
| 30 | [Application-Level Partitioning](<application_level_partitioning.md>) | concept-article | 1 |
| 31 | [Calling Natively Compiled Stored Procedures from Data Access Applications](<calling_natively_compiled_stored_procedures_f/_index.md>) | concept-article | 4 |
| 32 | [Application pattern for partitioning memory-optimized tables](<application_pattern_for_partitioning_memory_o/_index.md>) | concept-article | 2 |
| 33 | [Creating Natively Compiled Stored Procedures](<creating_natively_compiled_stored_procedures.md>) | concept-article | 1 |
| 34 | [Create and Access Tables in TempDB from Stored Procedures](<create_and_access_tables_in_tempdb_from_store.md>) | concept-article | 1 |
| 35 | [Cross-Database Queries](<cross_database_queries.md>) | concept-article | 1 |
| 36 | [Simulate an IF-WHILE EXISTS statement in a natively compiled module](<simulating_an_if_while_exists_statement_in_a.md>) | concept-article | 1 |
| 37 | [Implementing SQL_VARIANT in a Memory-Optimized Table](<implementing_sql_variant_in_a_memory_optimize.md>) | concept-article | 1 |
| 38 | [Transactions with memory-optimized tables](<transactions_with_memory_optimized_tables/_index.md>) | concept-article | 6 |
| 39 | [Piecemeal Restore of Databases With Memory-Optimized Tables](<piecemeal_restore_of_databases_with_memory_op.md>) | concept-article | 1 |
| 40 | [Statistics for Memory-Optimized Tables](<statistics_for_memory_optimized_tables.md>) | concept-article | 1 |
| 41 | [Faster temp table and table variable by using memory optimization](<faster_temp_table_and_table_variable_by_using/_index.md>) | concept-article | 7 |
| 42 | [SQL Server Management Studio Support for In-Memory OLTP](<sql_server_management_studio_support_for_in_m/_index.md>) | concept-article | 2 |
| 43 | [Monitor and troubleshoot memory usage with in-memory OLTP](<monitor_and_troubleshoot_memory_usage/_index.md>) | tutorial | 3 |
| 44 | [Survey of Initial Areas in In-Memory OLTP](<survey_of_initial_areas_in_in_memory_oltp/_index.md>) | how-to | 11 |
| 45 | [Plan your adoption of In-Memory OLTP Features in SQL Server](<plan_your_adoption_of_in_memory_oltp_features/_index.md>) | how-to | 6 |
| 46 | [Requirements for using memory-optimized tables](<requirements_for_using_memory_optimized_table.md>) | checklist | 1 |
| 47 | [Determine if a table or stored procedure should be ported to In-Memory OLTP](<determining_if_a_table_or_stored_procedure_sh/_index.md>) | how-to | 2 |
| 48 | [Table and row size in memory-optimized tables](<table_and_row_size_in_memory_optimized_tables/_index.md>) | how-to | 3 |
| 49 | [Estimate Memory Requirements for Memory-Optimized Tables](<estimate_memory_requirements_for_memory_optim/_index.md>) | how-to | 3 |
| 50 | [Best Practices for Calling Natively Compiled Stored Procedures](<best_practices_for_calling_natively_compiled.md>) | best-practice | 1 |
| 51 | [Restore and recovery of memory-optimized tables](<restore_and_recovery_of_memory_optimized_tabl.md>) | how-to | 1 |
| 52 | [A Guide to Query Processing for Memory-Optimized Tables](<a_guide_to_query_processing_for_memory_optimi/_index.md>) | how-to | 5 |
| 53 | [Transact-SQL Constructs Not Supported by In-Memory OLTP](<transact_sql_constructs_not_supported_by_in_m/_index.md>) | error-reference | 5 |
| 54 | [Creating a Memory-Optimized Table and a Natively Compiled Stored Procedure](<creating_a_memory_optimized_table_and_a_nativ/_index.md>) | sample | 2 |
| 55 | [Demonstration: Performance Improvement of In-Memory OLTP](<demonstration_performance_improvement_of_in_m.md>) | how-to | 1 |
| 56 | [Sample database for in-memory OLTP](<sample_database_for_in_memory_oltp/_index.md>) | how-to | 9 |
| 57 | [Implementing MERGE Functionality in a Natively Compiled Stored Procedure](<implementing_merge_functionality_in_a_nativel.md>) | how-to | 1 |
| 58 | [Altering Memory-Optimized Tables](<altering_memory_optimized_tables.md>) | how-to | 1 |
| 59 | [Altering Natively Compiled T-SQL Modules](<altering_natively_compiled_t_sql_modules.md>) | how-to | 1 |
| 60 | [Implementing a CASE Expression in a Natively Compiled Stored Procedure](<implementing_a_case_expression_in_a_natively.md>) | how-to | 1 |
| 61 | [Resolve Out Of Memory issues](<resolve_out_of_memory_issues/_index.md>) | how-to | 5 |
| 62 | [How to create In-Memory OLTP App Control and managed installer policies](<create_in_memory_oltp_app_control_managed_ins/_index.md>) | how-to | 8 |
| 63 | [Bind a Database with Memory-Optimized Tables to a Resource Pool](<bind_a_database_with_memory_optimized_tables/_index.md>) | how-to | 5 |
| 64 | [Restore a Database and Bind it to a Resource Pool](<restore_a_database_and_bind_it_to_a_resource.md>) | how-to | 1 |
| 65 | [Monitoring Performance of Natively Compiled Stored Procedures](<monitoring_performance_of_natively_compiled_s.md>) | how-to | 1 |
| 66 | [PowerShell Cmdlet for Migration Evaluation](<powershell_cmdlet_for_migration_evaluation.md>) | reference | 1 |
| 67 | [Unsupported SQL Server Features for In-Memory OLTP](<unsupported_sql_server_features_for_in_memory.md>) | reference | 1 |
| 68 | [Supported data types for In-Memory OLTP](<supported_data_types_for_in_memory_oltp.md>) | reference | 1 |
| 69 | [SQL Server Management Objects Support for In-Memory OLTP](<sql_server_management_objects_support_for_in.md>) | reference | 1 |
