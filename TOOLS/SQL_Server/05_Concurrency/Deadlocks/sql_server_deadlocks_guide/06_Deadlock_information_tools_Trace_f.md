---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide/06_Deadlock_information_tools_Trace_f"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide - Deadlock information tools - Trace flag 1204 and trace flag 1222

[← Deadlock information tools - Deadlock extended event](<05_Deadlock_information_tools_Deadloc.md>) · [Deadlock information tools - Profiler deadlock graph event →](<07_Deadlock_information_tools_Profile.md>) · section 6/12 of [Deadlocks guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When deadlocks occur and trace flag 1204 or trace flag 1222 is enabled, deadlock details are reported in the SQL Server error log. Trace flag 1204 reports deadlock information formatted by each node involved in the deadlock. Trace flag 1222 formats deadlock information, first by processes and then by resources. It's possible to enable both trace flags to obtain two representations of the same deadlock event.

> **Important**
> Avoid using trace flags 1204 and 1222 on workload-intensive systems that are experiencing deadlocks. Using these trace flags might introduce performance issues. Instead, use the [Deadlock extended event](#deadlock_xevent) to capture the necessary information.

In addition to defining the properties of trace flags 1204 and 1222, the following table also shows the similarities and differences.

| Property | Trace flag 1204 and trace flag 1222 | Trace flag 1204 only | Trace flag 1222 only |
| --- | --- | --- | --- |
| Output format | Output is captured in the SQL Server error log. | Focused on the nodes involved in the deadlock. Each node has a dedicated section, and the final section describes the deadlock victim. | Returns information in an XML-like format that doesn't conform to an XML Schema Definition (XSD) schema. The format has three major sections. The first section declares the deadlock victim. The second section describes each process involved in the deadlock. The third section describes the resources that are synonymous with nodes in trace flag 1204. |
| Identifying attributes | `SPID:<x> ECID:<x>.` Identifies the session ID thread in cases of parallel processes. The entry `SPID:<x> ECID:0`, where `<x>` is replaced by the SPID value, represents the main thread. The entry `SPID:<x> ECID:<y>`, where `<x>` is replaced by the SPID value and `<y>` is greater than 0, represents the execution context for the same SPID.<br /><br />`BatchID` (`sbid` for trace flag 1222). Identifies the batch from which code execution is requesting or holding a lock. When Multiple Active Result Sets (MARS) is disabled, the BatchID value is 0. When MARS is enabled, the value for active batches is 1 to *n*. If there are no active batches in the session, BatchID is 0.<br /><br />`Mode` Specifies the type of lock for a particular resource that is requested, granted, or waited on by a thread. Mode can be Intent Shared (`IS`), Shared (`S`), Update (`U`), Intent Exclusive (`IX`), Shared with Intent Exclusive (`SIX`), and Exclusive (`X`).<br /><br />`Line #` (`line` for trace flag 1222). Lists the line number in the current batch of statements that was being executed when the deadlock occurred.<br /><br />`Input Buf` (`inputbuf` for trace flag 1222). Lists all the statements in the current batch. | `Node` Represents the entry number in the deadlock chain.<br /><br />`Lists` The lock owner can be part of these lists:<br /><br />`Grant List` Enumerates the current owners of the resource.<br /><br />`Convert List` Enumerates the current owners that are trying to convert their locks to a higher level.<br /><br />`Wait List` Enumerates current new lock requests for the resource.<br /><br />`Statement Type` Describes the type of statement (`SELECT`, `INSERT`, `UPDATE`, or `DELETE`) on which the threads have permissions.<br /><br />`Victim Resource Owner` Specifies the participating thread that the Database Engine chooses as the victim to break the deadlock cycle. The chosen thread and all of its execution contexts are terminated.<br /><br />`Next Branch` Represents the two or more execution contexts from the same SPID that are involved in the deadlock cycle. | `deadlock victim` Represents the physical memory address of the task (see [sys.dm_os_tasks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-tasks-transact-sql)) that was selected as a deadlock victim. The value might be zero in the case of an unresolved deadlock.<br /><br />`executionstack` Represents the Transact-SQL call stack that is being executed at the time the deadlock occurs.<br /><br />`priority` Represents deadlock priority.<br /><br />`logused` Log space used by the task.<br /><br />`owner id` The ID of the transaction that has control of the request.<br /><br />`status` State of the task. For more information, see [sys.dm_os_tasks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-tasks-transact-sql).<br /><br />`waitresource` The resource needed by the task.<br /><br />`waittime` Time in milliseconds waiting for the resource.<br /><br />`schedulerid` The scheduler associated with this task. See [sys.dm_os_schedulers](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-schedulers-transact-sql).<br /><br />`hostname` The name of the workstation.<br /><br />`isolationlevel` The current transaction isolation level.<br /><br />`Xactid` The ID of the transaction that has control of the request.<br /><br />`currentdb` The ID of the database.<br /><br />`lastbatchstarted` The last time a client process started batch execution.<br /><br />`lastbatchcompleted` The last time a client process completed batch execution.<br /><br />`clientoption1` and `clientoption2` The set options on this session. These values are bitmasks representing the options usually controlled by `SET` statements such as `SET NOCOUNT` and `SET XACTABORT`. For more information, see [@@OPTIONS](https://learn.microsoft.com/en-us/sql/t-sql/functions/options-transact-sql).<br /><br />`associatedObjectId` Represents the HoBT (heap or B-tree) ID. |
| Resource attributes | `RID` identifies the single row within a table on which a lock is held or requested. RID is represented as RID: `db_id:file_id:page_no:row_no`. For example, `RID: 6:1:20789:0`.<br /><br />`OBJECT` identifies the table on which a lock is held or requested. `OBJECT` is represented as `OBJECT: db_id:object_id`. For example, `TAB: 6:2009058193`.<br /><br />`KEY` Identifies the key range within an index on which a lock is held or requested. KEY is represented as KEY: `db_id:hobt_id` (*index key hash value*). For example, `KEY: 6:72057594057457664 (350007a4d329)`.<br /><br />`PAG` Identifies the page resource on which a lock is held or requested. `PAG` is represented as `PAG: db_id:file_id:page_no`. For example, `PAG: 6:1:20789`.<br /><br />`EXT` Identifies the extent structure. `EXT` is represented as `EXT: db_id:file_id:extent_no`. For example, `EXT: 6:1:9`.<br /><br />`DB` Identifies the database lock. `DB` is represented in one of the following ways:<br /><br />`DB: db_id`<br /><br />`DB: db_id[BULK-OP-DB]`, which identifies the database lock taken by database backup.<br /><br />`DB: db_id[BULK-OP-LOG]`, which identifies the lock taken by the log backup.<br /><br />`APP` Identifies an application lock. `APP` is represented as `APP: lock_resource`. For example, `APP: Formf370f478`.<br /><br />`METADATA` Represents metadata resources involved in a deadlock. Because `METADATA` has many subresources, the value returned depends upon the subresource that has deadlocked. For example, `METADATA.USER_TYPE` returns `user_type_id = *integer_value*`. For more information about `METADATA` resources and subresources, see [sys.dm_tran_locks](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-tran-locks-transact-sql).<br /><br />`HOBT` Represents a heap or B-tree involved in a deadlock. | None exclusive to this trace flag. | None exclusive to this trace flag. |

#### Trace flag 1204 example

The following example shows the output when trace flag 1204 is turned on. In this case, the table in Node 1 is a heap with no indexes, and the table in Node 2 is a heap with a nonclustered index. The index key in Node 2 is being updated when the deadlock occurs.

```output
Deadlock encountered .... Printing deadlock information
Wait-for graph

Node:1

RID: 6:1:20789:0               CleanCnt:3 Mode:X Flags: 0x2
 Grant List 0:
   Owner:0x0315D6A0 Mode: X
     Flg:0x0 Ref:0 Life:02000000 SPID:55 ECID:0 XactLockInfo: 0x04D9E27C
   SPID: 55 ECID: 0 Statement Type: UPDATE Line #: 6
   Input Buf: Language Event:
BEGIN TRANSACTION
   EXEC usp_p2
 Requested By:
   ResType:LockOwner Stype:'OR'Xdes:0x03A3DAD0
     Mode: U SPID:54 BatchID:0 ECID:0 TaskProxy:(0x04976374) Value:0x315d200 Cost:(0/868)

Node:2

KEY: 6:72057594057457664 (350007a4d329) CleanCnt:2 Mode:X Flags: 0x0
 Grant List 0:
   Owner:0x0315D140 Mode: X
     Flg:0x0 Ref:0 Life:02000000 SPID:54 ECID:0 XactLockInfo: 0x03A3DAF4
   SPID: 54 ECID: 0 Statement Type: UPDATE Line #: 6
   Input Buf: Language Event:
     BEGIN TRANSACTION
       EXEC usp_p1
 Requested By:
   ResType:LockOwner Stype:'OR'Xdes:0x04D9E258
     Mode: U SPID:55 BatchID:0 ECID:0 TaskProxy:(0x0475E374) Value:0x315d4a0 Cost:(0/380)

Victim Resource Owner:
 ResType:LockOwner Stype:'OR'Xdes:0x04D9E258
     Mode: U SPID:55 BatchID:0 ECID:0 TaskProxy:(0x0475E374) Value:0x315d4a0 Cost:(0/380)
```

#### Trace flag 1222 example

The following example shows the output when trace flag 1222 is turned on. In this case, one table is a heap with no indexes, and the other table is a heap with a nonclustered index. In the second table, the index key is being updated when the deadlock occurs.

```output
deadlock-list
 deadlock victim=process689978
  process-list
   process id=process6891f8 taskpriority=0 logused=868
   waitresource=RID: 6:1:20789:0 waittime=1359 ownerId=310444
   transactionname=user_transaction
   lasttranstarted=2022-02-05T11:22:42.733 XDES=0x3a3dad0
   lockMode=U schedulerid=1 kpid=1952 status=suspended spid=54
   sbid=0 ecid=0 priority=0 transcount=2
   lastbatchstarted=2022-02-05T11:22:42.733
   lastbatchcompleted=2022-02-05T11:22:42.733
   clientapp=Microsoft SQL Server Management Studio - Query
   hostname=TEST_SERVER hostpid=2216 loginname=DOMAIN\user
   isolationlevel=read committed (2) xactid=310444 currentdb=6
   lockTimeout=4294967295 clientoption1=671090784 clientoption2=390200
    executionStack
     frame procname=AdventureWorks2022.dbo.usp_p1 line=6 stmtstart=202
     sqlhandle=0x0300060013e6446b027cbb00c69600000100000000000000
     UPDATE T2 SET COL1 = 3 WHERE COL1 = 1;
     frame procname=adhoc line=3 stmtstart=44
     sqlhandle=0x01000600856aa70f503b8104000000000000000000000000
     EXEC usp_p1
    inputbuf
      BEGIN TRANSACTION
       EXEC usp_p1
   process id=process689978 taskpriority=0 logused=380
   waitresource=KEY: 6:72057594057457664 (350007a4d329)
   waittime=5015 ownerId=310462 transactionname=user_transaction
   lasttranstarted=2022-02-05T11:22:44.077 XDES=0x4d9e258 lockMode=U
   schedulerid=1 kpid=3024 status=suspended spid=55 sbid=0 ecid=0
   priority=0 transcount=2 lastbatchstarted=2022-02-05T11:22:44.077
   lastbatchcompleted=2022-02-05T11:22:44.077
   clientapp=Microsoft SQL Server Management Studio - Query
   hostname=TEST_SERVER hostpid=2216 loginname=DOMAIN\user
   isolationlevel=read committed (2) xactid=310462 currentdb=6
   lockTimeout=4294967295 clientoption1=671090784 clientoption2=390200
    executionStack
     frame procname=AdventureWorks2022.dbo.usp_p2 line=6 stmtstart=200
     sqlhandle=0x030006004c0a396c027cbb00c69600000100000000000000
     UPDATE T1 SET COL1 = 4 WHERE COL1 = 1;
     frame procname=adhoc line=3 stmtstart=44
     sqlhandle=0x01000600d688e709b85f8904000000000000000000000000
     EXEC usp_p2
    inputbuf
      BEGIN TRANSACTION
        EXEC usp_p2
  resource-list
   ridlock fileid=1 pageid=20789 dbid=6 objectname=AdventureWorks2022.dbo.T2
   id=lock3136940 mode=X associatedObjectId=72057594057392128
    owner-list
     owner id=process689978 mode=X
    waiter-list
     waiter id=process6891f8 mode=U requestType=wait
   keylock hobtid=72057594057457664 dbid=6 objectname=AdventureWorks2022.dbo.T1
   indexname=nci_T1_COL1 id=lock3136fc0 mode=X
   associatedObjectId=72057594057457664
    owner-list
     owner id=process6891f8 mode=X
    waiter-list
     waiter id=process689978 mode=U requestType=wait
```
