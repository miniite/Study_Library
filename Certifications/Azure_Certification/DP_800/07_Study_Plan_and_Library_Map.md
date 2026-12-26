---
id: "Certifications/Azure_Certification/DP_800/07_Study_Plan_and_Library_Map"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/DP_800"
tools: ["Azure", "SQL_Server"]
license: "Personal study notes"
---

# DP-800 Study Plan and Library Cross-Reference

[↑ DP-800 hub](<_index.md>) · [← Exam day](<06_Exam_Day_and_Strategy.md>)

<!-- explainer:start -->
> A weighted study plan, a gap list (topics the library does not cover yet) and a one-page map from each skills-measured area to the existing notes that teach it.
<!-- explainer:end -->

## Weighted plan

| Priority | Area | Weight | Library coverage | Action |
|---|---|---|---|---|
| 1 | Domain 3 AI capabilities | 25-30 % | partial (vector similarity, RAG, chunking, vector index docs) | **learn hands-on**: external model, embeddings, `VECTOR_SEARCH`, hybrid + RRF, RAG call |
| 2 | 2.4 Azure integration (DAB, CES/CDC, Monitor) | part of 35-40 % | thin | write notes / labs |
| 3 | 2.3 CI/CD with SQL Database Projects | part of 35-40 % | GitHub Actions notes only | build one project + pipeline |
| 4 | 2.1 Security (AE, DDM, RLS) | part of 35-40 % | access control, TDE vs app encryption | lab DDM + RLS + Always Encrypted |
| 5 | 2.2 Performance and isolation | part of 35-40 % | strong | revise, then practise DMVs/Query Store |
| 6 | Domain 1 | 35-40 % | strong | revise new 2025 features (regex, fuzzy, JSON index, vector type) |

Suggested sequence: take the free practice assessment first to see your baseline, work the weakest domain, re-take, then schedule the exam while still motivated (rescheduling is allowed up to 24 h before).

## Known gaps in the library

Nothing in the library yet covers these bullets in depth: **Data API builder**, **Change Event Streaming**, **SQL Database Projects / SDK-style projects and DACPAC drift detection**, **Dynamic Data Masking and Row-Level Security as T-SQL walkthroughs**, **`CREATE EXTERNAL MODEL` / embedding generation**, **hybrid search with RRF**, **MCP servers for SQL/Fabric**. Good candidates for follow-up notes once you have tried them hands-on.

## Skill-to-library map

| Skills-measured area | Existing notes |
|---|---|
| Tables, data types, constraints | [Primary and unique keys](<../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Primary_and_Unique_Keys.md>), [Foreign keys](<../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Foreign_Keys.md>), [Referential actions](<../../../01_Databases_and_SQL/Database_Design/Constraints_and_Keys/Referential_Actions.md>), [Row storage and data types](<../../../TOOLS/SQL_Server/01_Architecture_and_Storage/Row_Storage_and_Data_Types/_index.md>), [Date and time types](<../../../TOOLS/SQL_Server/SQL_Server_Platform/Date_and_Time_Types.md>) |
| Indexes, columnstore, JSON/vector indexes | [SQL Server indexing](<../../../TOOLS/SQL_Server/02_Indexing/_index.md>), [Columnstore](<../../../TOOLS/SQL_Server/02_Indexing/Columnstore/_index.md>), [Filtered indexes](<../../../TOOLS/SQL_Server/T-SQL/Filtered_Indexes_and_Plan_Cache.md>), [Covering indexes](<../../../01_Databases_and_SQL/Query_Performance/Indexing/How_Indexes_Are_Used/Covering_Indexes_and_Index_Strategy_for_Sharding.md>) |
| Special tables | [In-Memory OLTP](<../../../TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/_index.md>), [Temporal and graph](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/Temporal_and_Graph_Tables/_index.md>), [PolyBase](<../../../TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/_index.md>) |
| Partitioning | [Partitioning strategy](<../../../01_Databases_and_SQL/Database_Operations/Partitioning/Partition_Pruning/Partitioning_Strategy.md>), [Partitioned indexes](<../../../TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/_index.md>) |
| Views, procedures, functions, triggers | [Views](<../../../01_Databases_and_SQL/Database_Objects/Views/Using_Views_Effectively.md>), [Stored procedures](<../../../01_Databases_and_SQL/Database_Objects/Stored_Procedures/Stored_Procedure_Fundamentals.md>), [Triggers](<../../../01_Databases_and_SQL/Database_Objects/Triggers/DML_vs_DDL_Triggers.md>), [Programmable objects](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/Programmable_Objects/_index.md>) |
| CTEs, windows, JSON, joins | [CTEs](<../../../TOOLS/SQL_Server/SQL_Server_Platform/CTEs_in_SQL_Server.md>), [Window functions](<../../../01_Databases_and_SQL/SQL_Language/Window_Functions/Window_Function_Fundamentals_and_Performance.md>), [JSON and XML](<../../../TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/_index.md>), [CROSS APPLY](<../../../TOOLS/SQL_Server/T-SQL/CROSS_APPLY_and_OUTER_APPLY.md>) |
| Security and auditing | [Access control and auditing](<../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/Database_Access_Control_and_Auditing.md>), [TDE vs application encryption](<../../../01_Databases_and_SQL/Database_Operations/Security_and_Access/Column-level_Access/TDE_vs_Application_Encryption.md>), [Privileges and roles](<../../../01_Databases_and_SQL/SQL_Language/SQL_Command_Types/Privileges_and_Roles.md>) |
| Performance | [Execution plans](<../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Reading_Execution_Plans.md>), [Query Store](<../../../TOOLS/SQL_Server/04_Query_Processing/Query_Store/_index.md>), [DMVs](<../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/_index.md>), [Wait statistics](<../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Wait_Statistics/_index.md>) |
| Isolation, blocking, deadlocks | [Isolation levels](<../../../01_Databases_and_SQL/Transactions_and_Concurrency/ACID_Transactions/Isolation_Levels_in_Transactions.md>), [Row versioning](<../../../TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/_index.md>), [Blocking](<../../../TOOLS/SQL_Server/05_Concurrency/Blocking_Analysis/_index.md>), [Deadlocks](<../../../TOOLS/SQL_Server/05_Concurrency/Deadlocks/_index.md>) |
| CI/CD | [Schema migration strategy](<../../../01_Databases_and_SQL/Database_Operations/Migrations/Concurrent_Index_Builds/Schema_Migration_Strategy.md>), [GitHub Actions secrets](<../../../TOOLS/Git_and_GitHub/GitHub_Actions/Secrets_in_Actions.md>), [Reusable workflows](<../../../TOOLS/Git_and_GitHub/GitHub_Actions/Reusable_Workflows.md>) |
| Azure deployment | [Azure and hybrid operations](<../../../TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/_index.md>), [Azure tools](<../../../TOOLS/Azure/_index.md>) |
| Vectors and RAG | [Vector similarity in SQL](<../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/Vector_Similarity_in_SQL.md>), [RAG metrics in SQL](<../../../01_Databases_and_SQL/SQL_Language/SQL_Fundamentals/RAG_Metrics_in_SQL.md>), [Chunking](<../../../11_AI_and_ML/LLM_Applications/Retrieval_and_RAG/Chunk_Size_and_Retrieval_Quality.md>), [Re-ranking](<../../../11_AI_and_ML/LLM_Applications/Retrieval_and_RAG/Re-ranking.md>) |

## Official resources

- Study guide: <https://learn.microsoft.com/credentials/certifications/resources/study-guides/dp-800>
- Practice assessment: <https://aka.ms/DP800-PA> · prep hub: aka.ms/dp800/prepare · exam sandbox: <https://aka.ms/examdemo>
- Docs: SQL Server 2025 (`sql-server-ver17`), Fabric, Azure SQL. The study guide page itself lists no DP-800-specific Learn path and points to the DP-750 exam page for "get trained"; confirm current Learn paths on the exam page.
- Exam readiness videos: Learn "Exam Readiness Zone" and "Data Exposed".
