---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshooting/02_Monitor_PolyBase_queries_using_DMV"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and troubleshoot PolyBase - Monitor PolyBase queries using DMVs

[← Catalog views + Dynamic management views](<01_Catalog_views_Dynamic_management_v.md>) · [View the PolyBase query plan →](<03_View_the_PolyBase_query_plan.md>) · section 2/5 of [Monitor and troubleshoot PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - To troubleshoot PolyBase, use these views and DMVs. View PolyBase query plan, monitor nodes in a PolyBase group, and set up Hadoop name node high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor and troubleshoot PolyBase queries using the following DMVs. Consider also the following [performance considerations in PolyBase for SQL Server](<../polybase_performance.md>).

1. **Find the longest running queries**  

   Record the execution ID of the longest running query.

   ```sql
    -- Find the longest running query  
   SELECT execution_id, st.text, dr.total_elapsed_time  
   FROM sys.dm_exec_distributed_requests  dr  
         cross apply sys.dm_exec_sql_text(sql_handle) st  
   ORDER BY total_elapsed_time DESC;  
   ```

1. **Find the longest running step of the distributed query**  

   Use the execution ID recorded in the previous step. Record the step index of the longest running step.

   Check the `location_type` of longest running step:  

   - Head or Compute: implies a SQL operation. Proceed with Step 3a.

      - DMS: implies a PolyBase Data Movement Service operation. Proceed with Step 3b.

      ```sql  
      -- Find the longest running step of the distributed query plan  
      SELECT execution_id, step_index, operation_type, distribution_type,   
      location_type, status, total_elapsed_time, command   
      FROM sys.dm_exec_distributed_request_steps   
      WHERE execution_id = 'QID4547'   
      ORDER BY total_elapsed_time DESC;  
      ```  

1. **Find the execution progress of the longest running step**  

   1. **Find the execution progress of a SQL step**  

      Use the execution ID and step index recorded in the previous steps.

      ```sql  
      -- Find the execution progress of SQL step    
      SELECT execution_id, step_index, distribution_id, status,   
      total_elapsed_time, row_count, command   
      FROM sys.dm_exec_distributed_sql_requests   
      WHERE execution_id = 'QID4547' and step_index = 1;  
      ```  

   1. **Find the execution progress of a DMS step**

      Use the execution ID and step index recorded in the previous steps.

      ```sql  
      -- Find the execution progress of DMS step    
      SELECT execution_id, step_index, dms_step_index, status,   
      type, bytes_processed, total_elapsed_time  
      FROM sys.dm_exec_dms_workers   
      WHERE execution_id = 'QID4547'   
      ORDER BY total_elapsed_time DESC;
      ```  

1. **Find the information about external DMS operations**  

   Use the execution ID and step index recorded in the previous steps.

   ```sql  
   SELECT execution_id, step_index, dms_step_index, compute_node_id,   
   type, input_name, length, total_elapsed_time, status   
   FROM sys.dm_exec_external_work   
   WHERE execution_id = 'QID4547' and step_index = 7   
   ORDER BY total_elapsed_time DESC;  
   ```
