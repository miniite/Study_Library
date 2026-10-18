---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/logical_replication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Logical replication

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication)

<!-- explainer:start -->
> **From Microsoft Learn** - Logical replication in Lakebase moves row-level changes between a Lakebase Postgres database and another Postgres database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/logical-replication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Logical replication is native Postgres replication that streams row-level changes between a Lakebase database and another Postgres database. Lakebase can act as a subscriber that receives changes from an external publisher, or as a publisher that sends changes to an external subscriber.

Use logical replication to migrate an existing Postgres database into Lakebase, to replicate between Lakebase databases in different regions, or to stream changes from Lakebase to an external Postgres database.

## Get started

To get started, replicate an external Postgres database into Lakebase. The guide walks through preparing the source, subscribing from Lakebase, and verifying that changes arrive. See [Replicate data into Lakebase](<logical_replication_subscription.md>).

## Use cases

| Use case | What it does | Guide |
| --- | --- | --- |
| Migrate a Postgres database into Lakebase | Lakebase subscribes to an external Postgres publisher and copies its data in, then keeps it current until you cut over. | [Replicate data into Lakebase](<logical_replication_subscription.md>) |
| Replicate between Lakebase databases in different regions | Keep a Lakebase database in another region in sync, for example for cross-region reads or disaster recovery. | [Replicate data from Lakebase](<logical_replication_publication.md>) |
| Stream changes to an external Postgres | Lakebase publishes changes to an external Postgres subscriber. | [Replicate data from Lakebase](<logical_replication_publication.md>) |

## How logical replication works

A publisher defines a publication, the set of tables whose changes it sends. A subscriber creates a subscription that connects to the publisher, copies the existing data, and then applies each insert, update, and delete as it happens. Which database connects to which determines the network direction:

![The two logical replication directions. Lakebase as subscriber: an external Postgres publisher sends changes to Lakebase, which dials out to the publisher. Lakebase as publisher: Lakebase publishes changes and an external Postgres subscriber dials in to receive them.](<../_media/lakebase_logical_replication_fb99df_322624.png>)

## Logical replication and other data movement methods

Logical replication moves data between Postgres databases. To move Postgres changes into the lakehouse instead, use [Lakebase Change Data Feed](<lakebase_cdf/_index.md>), which writes changes to a Unity Catalog managed Delta table. For a full comparison of the ways to move data in and out of Lakebase, see [Move data in and out of Lakebase](<move_data_in_and_out.md>).

## Limitations

- Logical replication is available on AWS and Azure.
- Logical replication runs over public networking. Private Link is not supported for either direction. The subscriber connection is governed by the account network policy's allowed internet destinations, and the publisher connection is governed by the workspace IP access list.
- Replication between Lakebase databases in the same region is not supported. A subscription from one Lakebase database to another in the same region does not connect. Replication between Lakebase databases in different regions is supported.
- Replication runs on the primary compute, not on read replicas.
- Logical replication copies data, not schema. Create target tables before you start replication. Later schema changes are not replicated.
- Foreign tables are not replicated.

## Next steps

- **Migrate into Lakebase**: Replicate an existing Postgres database into Lakebase. See [Replicate data into Lakebase](<logical_replication_subscription.md>).
- **Compare methods**: Choose the right way to move data in and out of Lakebase. See [Move data in and out of Lakebase](<move_data_in_and_out.md>).
