---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_addmergearticle_transact_sql/04_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addmergearticle-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_addmergearticle (Transact-SQL) - Remarks

[← Return code values](<03_Return_code_values.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [sys.sp_addmergearticle (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Adds an article to an existing merge publication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addmergearticle-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addmergearticle-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`sp_addmergearticle` is used in merge replication.

When you publish objects, their definitions are copied to Subscribers. If you're publishing a database object that depends on one or more other objects, you must publish all referenced objects. For example, if you publish a view that depends on a table, you must publish the table also.

If you specify a value of `3` for *@partition_options*:

- There can be only a single subscription for each partition of data in that article. If a second subscription is created in which the filtering criterion of the new subscription resolves to the same partition as the existing subscription, the existing subscription is dropped.

- Metadata is cleaned-up whenever the Merge Agent runs and the partitioned snapshot expires more quickly. When using this option, you should consider enabling subscriber requested partitioned snapshot. For more information, see [Create a Snapshot for a Merge Publication with Parameterized Filters](https://learn.microsoft.com/en-us/sql/relational-databases/replication/create-a-snapshot-for-a-merge-publication-with-parameterized-filters).

If you add an article with a static horizontal filter, using *@subset_filterclause*, to an existing publication with articles that have parameterized filters, subscriptions must be reinitialized.

When you specify *@processing_order*, we recommend leaving gaps between the article order values, which makes it easier to set new values in the future. For example, if you have three articles, `Article1`, `Article2`, and `Article3`, set *@processing_order* to `10`, `20`, and `30`, rather than `1`, `2`, and `3`. For more information, see [Specify Merge Replication properties](https://learn.microsoft.com/en-us/sql/relational-databases/replication/merge/specify-merge-replication-properties).

### Default schema option table

This table describes the default value that the stored procedure sets, if a `NULL` value is specified for *@schema_option*, which depends on article type.

| Article type | Schema option value |
| --- | --- |
| `func schema only` | `0x01` |
| `indexed view schema only` | `0x01` |
| `proc schema only` | `0x01` |
| `table` | `0x0C034FD1` - SQL Server 2005 (9.x) and later compatible publications with a native mode snapshot.<br /><br />`0x08034FF1` - SQL Server 2005 (9.x) and later compatible publications with a character mode snapshot. |
| `view schema only` | `0x01` |

> **Note**
> If the publication supports earlier versions of SQL Server, the default schema option for `table` is `0x30034FF1`.

### Valid schema option table

The following table describes the allowed values *@schema_option* depending on article type.

| Article type | Schema option values |
| --- | --- |
| `func schema only` | `0x01` and `0x2000` |
| `indexed view schema only` | `0x01`, `0x040`, `0x0100`, `0x2000`, `0x40000`, `0x1000000`, and `0x200000` |
| `proc schema only` | `0x01` and `0x2000` |
| `table` | All options. |
| `view schema only` | `0x01`, `0x040`, `0x0100`, `0x2000`, `0x40000`, `0x1000000`, and `0x200000` |

## Examples



## Permissions

Requires membership in the **sysadmin** fixed server role or the **db_owner** fixed database role.
