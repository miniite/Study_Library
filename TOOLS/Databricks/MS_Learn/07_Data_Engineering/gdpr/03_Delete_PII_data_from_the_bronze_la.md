---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/gdpr/03_Delete_PII_data_from_the_bronze_la"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare your data for GDPR compliance - Delete PII data from the bronze layer

[← Regularly maintain tables to remove data from historical files](<02_Regularly_maintain_tables_to_remov.md>) · [Propagate changes from bronze to silver and gold layers →](<04_Propagate_changes_from_bronze_to_s.md>) · section 3/5 of [Prepare your data for GDPR compliance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Handle GDPR and CCPA right-to-be-forgotten requests: delete PII from Delta Lake tables, materialized views, and streaming tables, then propagate deletes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr](https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Depending on the design of your lakehouse, you might be able to sever the link between PII and non-PII user data. For example, if you are using a non-natural key such as `user_id` instead of a natural key like email, you can delete PII data, which leaves non-PII data in place.

The rest of this article handles RTBF by completely deleting user records from all bronze tables. You can delete data by executing a `DELETE` command, as shown in the following code:

```python
spark.sql("DELETE FROM bronze.users WHERE user_id = 5")
```

When deleting a large number of records together at one time, we recommend using the `MERGE` command. The code below assumes that you have a control table called `gdpr_control_table` which contains a `user_id` column. You insert a record into this table for every user who has requested the “right to be forgotten” into this table.

The `MERGE` command specifies the condition for matching rows. In this example, it matches records from `target_table` with records in `gdpr_control_table` based on the `user_id`. If there is a match (for example, a `user_id` in both the `target_table` and the `gdpr_control_table`), the row in the `target_table` is deleted. After this `MERGE` command is successful, update the control table to confirm that the request has been processed.

```
spark.sql("""
  MERGE INTO target
  USING (
    SELECT user_id
    FROM gdpr_control_table
  ) AS source
  ON target.user_id = source.user_id
  WHEN MATCHED THEN DELETE
""")
```
