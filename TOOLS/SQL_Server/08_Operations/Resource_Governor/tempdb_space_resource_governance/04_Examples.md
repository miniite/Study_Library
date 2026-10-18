---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance/04_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tempdb space resource governance - Examples

[← Best practices for tempdb space resource governance](<03_Best_practices_for_tempdb_space_re.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Tempdb space resource governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use Resource Governor to prevent runaway workloads from consuming a large amount of space in tempdb.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### View tempdb data file configuration

The following query shows the current `tempdb` data file configuration:

```sql
SELECT file_id,
       name,
       size * 8. / 1024 AS size_mb,
       IIF (max_size = -1, NULL, max_size * 8. / 1024) AS maxsize_mb,
       IIF (is_percent_growth = 0, growth * 8. / 1024, NULL) AS filegrowth_mb,
       IIF (is_percent_growth = 1, growth, NULL) AS filegrowth_percent
FROM sys.master_files
WHERE database_id = 2
      AND type_desc = 'ROWS';
```

For a given file in the result set:

- If the `maxsize_mb` column is `NULL`, then `MAXSIZE` is `UNLIMITED`.
- When either `filegrowth_mb` or `filegrowth_percent` is zero, then `FILEGROWTH` is zero.

### View effective tempdb space limits per workload group

The following query shows the effective `tempdb` space consumption limit for each workload group. The limit is returned in megabytes for either **fixed limit** or **percent limit** configuration.

If the `group_effective_limit_mb` column is `NULL`, it means one of the following: 

- Neither fixed nor percent limit is configured.
- The [requirements](#percent-limit-configuration) for using the percent limit configuration aren't met.

```sql
SELECT wg.group_id,
       wg.name,
       tf.tempdb_max_size_mb,
       CASE
           WHEN wg.group_max_tempdb_data_mb IS NOT NULL
               THEN wg.group_max_tempdb_data_mb
           WHEN wg.group_max_tempdb_data_percent IS NOT NULL AND tf.tempdb_max_size_mb IS NOT NULL
               THEN 0.01 * wg.group_max_tempdb_data_percent * tf.tempdb_max_size_mb
       ELSE NULL END AS group_effective_limit_mb
FROM sys.resource_governor_workload_groups AS wg
CROSS APPLY (
    SELECT IIF (SUM(IIF (max_size <> -1
        AND growth > 0, 1, 0)) = COUNT(1) /* autogrow up to the maxsize */
        OR SUM(IIF (max_size = -1
        AND growth = 0, 1, 0)) = COUNT(1), /* pregrown and fixed */
        SUM(IIF (growth = 0, size, max_size)) * 8 / 1024., NULL) AS tempdb_max_size_mb
    FROM sys.master_files
    WHERE database_id = 2
        AND type_desc = 'ROWS'
) AS tf;
```

## Next step

> [!div class="nextstepaction"]
> [Tutorial: Examples to configure tempdb space resource governance](<../tempdb_space_resource_governance_walkthrough/_index.md>)
