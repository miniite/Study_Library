---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor_classifier_function/01_Classification"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-classifier-function"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor classifier function - Classification

[← overview](<_index.md>) · [Examples →](<02_Examples.md>) · section 1/2 of [Resource governor classifier function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - The resource governor classification process uses the classifier function to assign incoming sessions to a workload group based on session attributes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-classifier-function](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor-classifier-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With resource governor, each new session is classified into a workload group. The classifier is a scalar user-defined function that you create. It contains your desired logic to assign incoming sessions to a workload group. The scalar value returned by the classifier is the name of a workload group to assign to an incoming session.

If resource governor is enabled and a classifier function is specified in the resource governor configuration, then the function output determines the workload group used for new sessions. Otherwise, all user sessions are classified into the `default` workload group.

> **Note**
> The `internal` workload group is used for internal system requests only. You can't change the criteria used for assigning requests into the `internal` workload group, and you can't explicitly classify requests into the `internal` workload group.

You must complete the following steps to start using a classifier function:

1. Create the function in the `master` database using [CREATE FUNCTION](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql). The function must use schema binding.
1. Reference the function in the resource governor configuration using [ALTER RESOURCE GOVERNOR](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql) with the `CLASSIFIER_FUNCTION` parameter.
1. Make the new configuration effective using `ALTER RESOURCE GOVERNOR RECONFIGURE`.

> **Important**
> Client connection attempts might time out if the classifier function doesn't complete within the connection timeout period configured by the client. It is important that you create classifier functions that finish execution before connection timeout might occur.
>
> Keep the classifier function simple. Avoid using complex or time-consuming logic. If possible, avoid data access in the classifier.

The classifier function has the following characteristics and behaviors:

- The function is defined in the server scope (in the `master` database).
- The function is defined with schema binding. For more information, see [SCHEMABINDING](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql#schemabinding-1).
- The function is evaluated for every new session, even when connection pooling is enabled.
- The function returns the workload group context for the session. The session is assigned to the workload group returned by the classifier for the lifetime of the session.
- If the function returns `NULL`, `default`, or the name of a nonexistent workload group, the session is given the `default` workload group context. The session is also given the `default` context if the function fails for any reason.
- After a classifier function is added or removed using `ALTER RESOURCE GOVERNOR (WITH CLASSIFIER_FUNCTION = ...)` statement, the change takes effect only after `ALTER RESOURCE GOVERNOR RECONFIGURE` statement is executed.
- Only one function can be designated as a classifier at a time.
- The classifier function can't be modified or deleted unless its classifier status is removed using `ALTER RESOURCE GOVERNOR (WITH CLASSIFIER_FUNCTION = ...)` statement that sets the function name to `NULL` or to the name of another function.
- In the absence of a classifier function, all sessions are classified into the `default` group.
- The workload groups specified in the classifier function output are outside the scope of the schema binding restriction. For example, you can't drop a table referenced in the classifier function, but you can drop a workload group even if the classifier returns the name of that group.

### Enable DAC

For troubleshooting and diagnostic purposes, we recommend proactively enabling and getting familiar with the Dedicated Administrator Connection (DAC). The DAC isn't subject to resource governor classification. You can use a DAC to monitor and troubleshoot a classifier function even if your resource governor configuration malfunctions and makes other connections not usable. For more information, see [Diagnostic connection for database administrators](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/diagnostic-connection-for-database-administrators).

If a DAC isn't available for troubleshooting, you can [start the server in single user mode](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/start-sql-server-in-single-user-mode). Although the single user mode connection isn't subject to classification, it doesn't give you the ability to diagnose resource governor classification while it is running.

Once you connect using a DAC or connect in single user mode, you can [modify resource governor configuration](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-resource-governor-transact-sql) to remove a malfunctioning classifier function or [disable resource governor](<../disable_resource_governor.md>).

### Login process

In the context of resource governor, the login process for a session consists of the following steps:

1. Login authentication.
1. [Logon trigger](https://learn.microsoft.com/en-us/sql/relational-databases/triggers/logon-triggers) execution. Occurs only if logon triggers exist in the instance.
1. Classification.

When classification starts, resource governor executes the classifier function and uses the scalar value returned by the function to send requests to the matching workload group.

You can monitor the execution of logon triggers and the classifier function using [sys.dm_exec_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-sessions-transact-sql) and [sys.dm_exec_requests](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-requests-transact-sql) system views.
