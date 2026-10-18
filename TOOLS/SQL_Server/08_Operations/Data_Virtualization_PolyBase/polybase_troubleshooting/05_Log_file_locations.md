---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_troubleshooting/05_Log_file_locations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and troubleshoot PolyBase - Log file locations

[← Hadoop name node high availability](<04_Hadoop_name_node_high_availability.md>) · [overview ↑](<_index.md>) · section 5/5 of [Monitor and troubleshoot PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - To troubleshoot PolyBase, use these views and DMVs. View PolyBase query plan, monitor nodes in a PolyBase group, and set up Hadoop name node high availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Windows servers, the logs are located in the installation directory path, by default: `c:\Program Files\Microsoft SQL Server\MSSQLnn.InstanceName\MSSQL\Log\PolyBase\`.

In Linux servers, the logs are located by default in `/var/opt/mssql/log/polybase`.

PolyBase data movement log files:  
- `<INSTANCENAME>_<SERVERNAME>_Dms_errors.log`
- `<INSTANCENAME>_<SERVERNAME>_Dms_movement.log`

PolyBase engine service log files:  
- `<INSTANCENAME>_<SERVERNAME>_DWEngine_errors.log`
- `<INSTANCENAME>_<SERVERNAME>_DWEngine_movement.log`
- `<INSTANCENAME>_<SERVERNAME>_DWEngine_server.log`

In Windows, PolyBase Java log files:
- `<SERVERNAME> Dms polybase.log`
- `<SERVERNAME>_DWEngine_polybase.log`
 
In Linux, PolyBase Java log files:
- `/var/opt/mssql-extensibility/hdfs_bridge/log/hdfs_bridge_pdw.log`
- `/var/opt/mssql-extensibility/hdfs_bridge/log/hdfs_bridge_dms.log`

## Error messages and possible solutions

For common troubleshooting scenarios, see [PolyBase Errors and Possible Solutions](<../polybase_errors_and_possible_solutions.md>).

## Related content

- [Troubleshoot PolyBase Kerberos connectivity](<../polybase_troubleshoot_connectivity/_index.md>)
- [PolyBase errors and possible solutions](<../polybase_errors_and_possible_solutions.md>)
- [Performance considerations in PolyBase for SQL Server](<../polybase_performance.md>)
