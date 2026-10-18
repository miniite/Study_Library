---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/logical_replication_manage/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage and monitor logical replication - Troubleshooting

[← Remove a subscription or publication](<03_Remove_a_subscription_or_publicati.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage and monitor logical replication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Monitor logical replication in Lakebase, manage replication slots, and troubleshoot subscriptions, WAL growth, and scale to zero.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Symptom | Cause and resolution |
| --- | --- |
| The subscription does not connect. | Confirm the publisher is reachable and that the connection string, role, and password are correct. When Lakebase is the subscriber, confirm the publisher endpoint is on the account network policy allowlist. See [Replicate data into Lakebase](<../logical_replication_subscription.md#allowlist>). |
| A subscription to another Lakebase database hangs and does not connect. | Replication between Lakebase databases in the same region is not supported. The source and target must be in different regions. See [Limitations](<../logical_replication.md#limitations>). |
| `CREATE SUBSCRIPTION` fails with `restricted by Account Network Policies`. | Your account enforces a network policy and the publisher host is not in the allowed internet destinations. Add the host to the account network policy. See [Replicate data into Lakebase](<../logical_replication_subscription.md#allowlist>). |
| Storage grows and does not release. | A replication slot is retaining WAL because its subscriber is not consuming changes. If left unresolved, the publisher can run out of storage. Check retained WAL, then reconnect the subscriber or drop the slot. Storage is released only after the publisher recycles WAL. See [Replication slots and storage](#inactive-slots). |
| Rows do not arrive on the subscriber. | Confirm the target tables exist with matching names and columns, and that the publication includes the tables you expect. |

## Next steps

- **Migrate into Lakebase**: Replicate an existing Postgres database into Lakebase. See [Replicate data into Lakebase](<../logical_replication_subscription.md>).
- **Stream from Lakebase**: Publish changes to an external Postgres subscriber. See [Replicate data from Lakebase](<../logical_replication_publication.md>).
- **Understand the feature**: Review what logical replication is and when to use it. See [Logical replication](<../logical_replication.md>).
