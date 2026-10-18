---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/computes_and_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/computes-and-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Computes and endpoints

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/computes-and-endpoints)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how computes, endpoints, and compute instances relate across the Lakebase UI, API, and documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/computes-and-endpoints](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/computes-and-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Lakebase, you connect to your database through a **[Lakebase endpoint](https://learn.microsoft.com/en-us/azure/databricks/resources/glossary#l)**, a stable database access point. The endpoint has an `endpoint_id` (used in API, CLI, and Terraform paths) and a UID (used in the connection hostname). Behind the endpoint, one or more compute instances provide the processing power to run your queries. Your [connection strings](<connection_strings.md>) stay the same even as you scale compute resources or enable [high availability](<high_availability/_index.md>).

A [branch](<branches/_index.md>) typically has one read-write endpoint (your primary compute) and optionally one or more read-only endpoints ([read replicas](<read_replicas.md>)):

```
Branch: production
│
├── Endpoint: primary (ep-rapid-cherry-y12fhu7x)
│   └── Compute instance (read-write)
│
└── Endpoint: read-replica-1 (ep-cool-breeze-a8xk2m3p)
    └── Compute instance (read-only)
```

With [high availability](<high_availability/_index.md>), a single endpoint contains multiple compute instances. In the API, the endpoint's `group` field (`EndpointGroupSpec`) controls this configuration, including the number of compute instances and whether secondaries serve reads. Your connection string does not change:

```
Branch: production
│
├── Endpoint: primary (ep-rapid-cherry-y12fhu7x)
│   ├── Compute instance (read-write primary)
│   ├── Compute instance (secondary, failover)
│   └── Compute instance (secondary, failover)
│
└── Endpoint: read-replica-1 (ep-cool-breeze-a8xk2m3p)
    └── Compute instance (read-only)
```

The UI refers to these resources as **computes** and **read replicas**. The [API, SDKs, and CLI](<api_usage/_index.md>) call them **endpoints**, with an `endpoint_type` field that indicates the role:

| UI term | API `endpoint_type` |
| --- | --- |
| Primary compute | `ENDPOINT_TYPE_READ_WRITE` |
| Read replica | `ENDPOINT_TYPE_READ_ONLY` |

## Additional resources

- [Manage computes](<manage_computes/_index.md>)
- [Connection strings](<connection_strings.md>)
- [High availability](<high_availability/_index.md>)
- [Lakebase API guide](<api_usage/_index.md>)
