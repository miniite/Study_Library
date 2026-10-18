---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/resource_governor/03_Resource_concepts"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resource governor - Resource concepts

[← Interoperability and limitations](<02_Interoperability_and_limitations.md>) · [Resource governor tasks →](<04_Resource_governor_tasks.md>) · section 3/4 of [Resource governor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about the SQL Server resource governor feature that limits the amount of CPU, physical I/O, and memory that query workloads can use.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/resource-governor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following three concepts are fundamental to understanding and using resource governor:

- **Resource pool**. A resource pool represents a container for the physical resources of the server, such as CPU, memory, and I/O. Two built-in resource pools, `internal` and `default`, are always present. Resource governor also supports user-defined resource pools. Depending on configuration, resources in a resource pool can be shared with other pools or reserved. For more information, see [Resource governor resource pool](<../resource_governor_resource_pool/_index.md>).
- **Workload group**. A workload group represents a container for sessions that are classified in the same way. A workload group allows for aggregate monitoring of session and request resource consumption, and defines request policies. Each workload group is in a resource pool. Two built-in workload groups, `internal` and `default`, always exist and are mapped to the `internal` and `default` resource pools respectively. Resource governor also supports user-defined workload groups. For more information, see [Resource governor workload group](<../resource_governor_workload_group.md>).
- **Classification**. The classification process assigns incoming sessions to a workload group based on the attributes of the session such as login name or program name, using your custom classification logic. Once a session is classified into a workload group, all requests executing on that session are subject to the workload group policies. You define the classification logic by writing a scalar user-defined function, called a classifier function. For more information, see [Resource governor classifier function](<../resource_governor_classifier_function/_index.md>).

> **Note**
> Resource governor doesn't impose any controls on a [dedicated administrator connection (DAC)](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/diagnostic-connection-for-database-administrators). DAC queries always run in the `internal` workload group and resource pool.

The following illustration shows resource governor components and their relationship with each other within the Database Engine. From a processing perspective, the simplified flow is as follows:

- There's an incoming connection for a session (session 1 of `n`).
- The session is classified.
- Using the classification outcome, the session is assigned to a workload group, for example, `Group 4`.
- The workload group enforces its policies on all requests, and uses the resource pool it's associated with, for example, `Pool 2`.
- The resource pool provides and limits the resources required by the application, for example, `Application 3`.

![Diagram showing resource governor components and the processing of incoming sessions.](<../../../_media/resource_governor_components_7b6a47.png>)
