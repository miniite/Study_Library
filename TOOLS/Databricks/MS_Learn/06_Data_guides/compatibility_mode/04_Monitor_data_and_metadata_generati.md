---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/compatibility_mode/04_Monitor_data_and_metadata_generati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compatibility Mode - Monitor data and metadata generation status

[← Enable Compatibility Mode on tables](<03_Enable_Compatibility_Mode_on_table.md>) · [Read compatibility versions from external clients →](<05_Read_compatibility_versions_from_e.md>) · section 4/6 of [Compatibility Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Use Compatibility Mode to read Unity Catalog managed tables, streaming tables, and materialized views from external Delta and Iceberg clients while maintaining optimal performance on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Compatibility Mode generates data and metadata automatically and asynchronously. For Unity Catalog managed tables, generation occurs hourly by default, or based on your configured refresh interval. For streaming tables and materialized views, generation occurs after table updates when there are new commits.

To check whether data and metadata has been successfully generated:

1. Use `DESCRIBE HISTORY` to find the latest version of your source table:

   ```sql
   DESC HISTORY my_catalog.my_schema.my_table
   ```

   ![DESCRIBE HISTORY command to check latest source table version](<../../_media/compatibility_mode_monitoring_1_c839ee_1a2e7d.png>)

   This command returns the history of refreshes to Compatibility Mode, including the Delta Lake version and timestamp. The top row contains the latest version and timestamp.
2. Use `DESCRIBE EXTENDED` to find the corresponding version of Compatibility Mode:

   ```sql
   DESC EXTENDED my_catalog.my_schema.my_table
   ```

   ![DESCRIBE EXTENDED command to check Compatibility Mode version](<../../_media/compatibility_mode_monitoring_2_941cf5_7bb95f.png>)

   Look for fields under **Uniform Compatibility Information**:

   - **Last Refreshed Version**: The Delta Lake version that was last updated with Compatibility Mode
   - **Last Refreshed**: The timestamp of the last refresh

   Compatibility Mode is up-to-date if the table version matches the version found in step 1.
3. Use `DESC HISTORY` on the compatibility version itself:

   ```sql
   DESC HISTORY delta.`<compatibility_location>`
   ```

   ![DESCRIBE HISTORY command to check compatibility version history](<../../_media/compatibility_mode_monitoring_3_16e6ad_4e9c46.png>)
4. In Catalog Explorer, view the metadata fields for the compatibility version. Compatibility Mode is up-to-date if the Delta Lake version matches with the version found in step 3.

   ![Check latest table metadata version](<../../_media/compatibility_mode_monitoring_4_924cd2_c14f49.png>)

### Monitor costs

[Predictive Optimization](<../../21_Tables/predictive_optimization/_index.md>) handles the compute cluster that does automatic refreshes for Compatibility Mode. To view associated costs, query the system billing tables:

```sql
SELECT
  DATE_TRUNC('DAY', start_time) AS day,
  SUM(usage_quantity) AS dbus
FROM
  system.storage.predictive_optimization_operations_history
WHERE
  operation_type = "COMPATIBILITY_MODE_REFRESH"
GROUP BY 1
ORDER BY 1 DESC;
```

This query reports usage for automatic refreshes only. Costs for manual refreshes are associated with your compute, and there isn't a direct way to separately track those costs. Generally, the cost of a manual trigger is proportional to the cost of the initial write operation to the original table.

## Remove unused data files

To remove [unused data files](<../../21_Tables/vacuum/_index.md>) on the compatibility version of your table, use `VACUUM`:

```sql
VACUUM delta.`<compatibility_mode_location_path>`;
```

To find the Compatibility Mode location path, use the `DESCRIBE EXTENDED` command in [Check if Compatibility Mode is enabled](#check-enabled). In the output, the value of `delta.universalFormat.compatibility.location` is the location.
