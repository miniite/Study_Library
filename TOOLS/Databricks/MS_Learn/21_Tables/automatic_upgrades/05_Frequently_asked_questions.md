---
id: "TOOLS/Databricks/MS_Learn/21_Tables/automatic_upgrades/05_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic upgrades - Frequently asked questions

[← Limitations](<04_Limitations.md>) · [overview ↑](<_index.md>) · section 5/5 of [Automatic upgrades](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Automatic upgrades enable recommended features on Unity Catalog managed Delta Lake and Apache Iceberg tables without code changes or manual `ALTER TABLE` statements, after verifying workload compatibility over an observation window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades](https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following answers common questions about automatic upgrades.

### What are automatic upgrades for Unity Catalog managed tables?

See the introduction at the top of this page.

### How do automatic upgrades check for compatibility?

See [Verified workloads](#verified-workloads).

### Do automatic upgrades change my tables automatically?

Yes. After a feature is verified safe for a table, Databricks applies it through a lightweight background job. You can still turn off features on individual tables.

### If I turn off a feature on a table, can automatic upgrades turn it on again later?

No. After you turn off a feature that automatic upgrades added, automatic upgrades don't turn that feature on again for that table.

### Do automatic upgrades change my existing tables?

Yes, but only after the observation window confirms that every client that accessed the table supports the feature. Automatic liquid clustering is the exception: it applies only to newly created tables, never to existing ones, because doing so would change their existing data layout.

### How are automatic upgrades different from predictive optimization?

Predictive optimization maintains your data layout through operations such as compaction and vacuum, with the option to use automatic liquid clustering. Automatic upgrades turn on new table features, such as row tracking or Checkpoint V2. The two are complementary: one keeps tables well maintained, and the other keeps them current. Automatic liquid clustering is applied to new tables through automatic upgrades. See [Predictive optimization for Unity Catalog managed tables](<../predictive_optimization/_index.md>).

### How do automatic upgrades verify that a table is safe to upgrade?

Automatic upgrades only turn on generally available features that don't materially reduce performance or raise cost. Automatic upgrades wait through the observation window, require every accessing client to be compatible, skip tables they can't fully verify, and let you turn off any feature on a table at any time.

### If my table changed, how can I tell it was automatic upgrades?

Every change that automatic upgrades make appears in the table's `DESCRIBE HISTORY` output and the **History** tab in Catalog Explorer, marked distinctly from your own changes. For account-wide visibility, query `system.storage.table_auto_upgrade_operations_history` to see when any feature was added to any table. See [View table history](<../../06_Data_guides/database_objects_e3b4c9/05_View_table_contents_and_details.md#view-table-history>).

### Will automatic upgrades break a table that my external or open source tools read?

No. Tables accessed by external or open source clients are out of scope. Automatic upgrades only act when they can verify that every client accessing a table supports the feature.

### Which tables are eligible for automatic upgrades?

See [Requirements](#requirements) and [Limitations](#limitations).

### How long until my tables are upgraded? When will I see changes?

Automatic upgrades use the observation window to capture infrequent workloads, such as monthly batch jobs, quarterly reports, and ad hoc analysis, before acting. After a table is verified compatible, the feature is applied shortly afterward through a background job. When a feature rolls out for the first time, the rollout is gradual across customers and tables, so it can take about six months to reach your tables with compatible workloads.

### What do I need to do to turn on table features automatically in Databricks?

No action is required. Automatic upgrades evaluate and upgrade eligible tables without configuration.

### Can I turn off automatic upgrades for my whole account, or for a schema, catalog, or workspace?

Automatic upgrades can't be turned off entirely, but you can turn off any individual feature on a table at any time. After you do, automatic upgrades don't turn that feature on again for that table.

### Do automatic upgrades cost anything?

There is no charge for the automatic upgrade process (the background `ALTER TABLE` operations).

### Do features applied through automatic upgrades cost me anything?

In general, features that materially increase costs are excluded from automatic upgrades. Several applied features, such as deletion vectors and Parquet v2, lower storage and compute costs. Row tracking adds a minor one-time upfront cost on very large tables because it assigns a unique identifier to every row, but it also helps you save on Materialized views by enabling incremental refresh instead of a full recomputation.

### How can I keep track of features that will roll out through automatic upgrades in the future?

Check the [supported features](#supported-features) to see which features are in Public Preview and which will roll out to all customers soon. To be notified when new features ship, set up an RSS feed on the [Azure Databricks release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/) page. You can also check [What's coming?](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming).
