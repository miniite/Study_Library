---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transaction_modes/01_Non_interactive_transactions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction modes - Non-interactive transactions

[← overview](<_index.md>) · [Interactive transactions →](<02_Interactive_transactions.md>) · section 1/3 of [Transaction modes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Transactions on Azure Databricks support two modes: non-interactive (`BEGIN ATOMIC`) for automatic commit/rollback in jobs, and interactive (`BEGIN TRANSACTION`) for manual control in SQL editors and JDBC clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes](https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Non-interactive transactions use [SQL scripting](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-scripting) with the `ATOMIC` keyword. The [ATOMIC compound statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic) block runs all statements as a single atomic unit. All succeed together or all fail together.

**Supported compute**: Any [SQL warehouse](<../../18_Compute/sql_warehouse.md>), [serverless compute](<../../18_Compute/serverless.md>), or [cluster](<../../18_Compute/compute.md>) running Databricks Runtime 18.0 and above.

**Supported syntax**: Supports SQL, Scala `spark.sql` blocks, and PySpark `spark.sql` blocks.

Note

You can use non-interactive transactions within Structured Streaming's `forEachBatch` by calling `spark.sql("BEGIN ATOMIC ... END;")`. However, Structured Streaming checkpoints don't advance transactionally.

### Syntax

```sql
BEGIN ATOMIC
  statement1;
  statement2;
  statement3;
END;
```

Azure Databricks automatically commits all changes if all statements succeed. If any statement fails, Azure Databricks automatically rolls back all changes.

### Use in SQL editor

Run non-interactive transactions directly in the [SQL Editor](<../../09_Data_warehousing/queries.md>). Select the entire [ATOMIC compound statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic) block and run it as a single statement:

```sql
BEGIN ATOMIC
  DELETE FROM staging_sales WHERE load_date < current_date() - INTERVAL 7 DAYS;

  INSERT INTO staging_sales
  SELECT * FROM raw_sales WHERE load_date = current_date();

  MERGE INTO sales AS target
  USING staging_sales AS source
  ON target.sale_id = source.sale_id
  WHEN MATCHED THEN UPDATE SET *
  WHEN NOT MATCHED THEN INSERT *;
END;
```

### Use in notebooks

Run non-interactive transactions in notebooks using SQL cells or programmatic APIs.

#### SQL

```sql
BEGIN ATOMIC
  UPDATE inventory SET quantity = quantity - 10 WHERE product_id = 2001;
  UPDATE inventory SET quantity = quantity + 10 WHERE product_id = 2002;
  INSERT INTO inventory_moves (from_product, to_product, quantity, move_date)
  VALUES (2001, 2002, 10, current_date());
END;
```

#### Python

```python
spark.sql("""
BEGIN ATOMIC
  UPDATE inventory SET quantity = quantity - 10 WHERE product_id = 2001;
  UPDATE inventory SET quantity = quantity + 10 WHERE product_id = 2002;
  INSERT INTO inventory_moves (from_product, to_product, quantity, move_date)
  VALUES (2001, 2002, 10, current_date());
END;
""")
```

#### Scala

```scala
spark.sql("""
BEGIN ATOMIC
  UPDATE inventory SET quantity = quantity - 10 WHERE product_id = 2001;
  UPDATE inventory SET quantity = quantity + 10 WHERE product_id = 2002;
  INSERT INTO inventory_moves (from_product, to_product, quantity, move_date)
  VALUES (2001, 2002, 10, current_date());
END;
""")
```

### Use in scheduled jobs

Non-interactive transactions work well in scheduled jobs because they automatically handle commit and rollback:

```sql
BEGIN ATOMIC
  -- Clear previous staging data
  DELETE FROM staging_daily_sales WHERE load_date = current_date();

  -- Load new data
  INSERT INTO staging_daily_sales
  SELECT sale_id, customer_id, amount, sale_date, current_date() as load_date
  FROM raw_sales
  WHERE sale_date = current_date() - INTERVAL 1 DAY;

  -- Validate row count (fails transaction if no data)
  IF (SELECT COUNT(*) FROM staging_daily_sales WHERE load_date = current_date()) = 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No sales data loaded for yesterday';
  END IF;

  -- Merge into production
  MERGE INTO daily_sales AS target
  USING staging_daily_sales AS source
  ON target.sale_id = source.sale_id
  WHEN MATCHED THEN UPDATE SET *
  WHEN NOT MATCHED THEN INSERT *;
END;
```

If any statement fails, including the assertion, the entire transaction rolls back automatically.

### Use with JDBC

External clients can run non-interactive transactions.

#### JDBC

```java
String sql = """
    BEGIN ATOMIC
      INSERT INTO orders (order_id, total) VALUES (1001, 500.00);
      UPDATE customers SET last_order = CURRENT_DATE() WHERE customer_id = 5001;
    END;
    """;

Statement stmt = conn.createStatement();
stmt.execute(sql);
```

### Use with Statement Execution API

Run non-interactive transactions using the [Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution):

```python
import requests

sql = """
BEGIN ATOMIC
  INSERT INTO sales (sale_id, amount) VALUES (3001, 750.00);
  UPDATE daily_totals SET total = total + 750.00 WHERE sale_date = CURRENT_DATE();
END;
"""

response = requests.post(
    f"{workspace_url}/api/2.0/sql/statements",
    headers={"Authorization": f"Bearer {token}"},
    json={
        "warehouse_id": warehouse_id,
        "statement": sql,
        "wait_timeout": "30s"
    }
)
```

### ETL patterns

The following patterns demonstrate common ETL workflows using non-interactive transactions.

#### Staging and validation pattern

This pattern loads data into a staging area, validates data quality, and merges validated records into production tables:

```sql
BEGIN ATOMIC
  -- Load into staging
  INSERT INTO staging_customers
  SELECT * FROM external_source
  WHERE ingest_date = current_date();

  -- Validate data quality
  IF (SELECT COUNT(*) FROM staging_customers WHERE email NOT LIKE '%@%') > 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Invalid email addresses found';
  END IF;

  -- Merge validated data
  MERGE INTO customers AS target
  USING staging_customers AS source
  ON target.customer_id = source.customer_id
  WHEN MATCHED THEN UPDATE SET *
  WHEN NOT MATCHED THEN INSERT *;

  -- Update metadata
  UPDATE etl_metadata
  SET last_load_date = current_date(),
      rows_processed = (SELECT COUNT(*) FROM staging_customers)
  WHERE table_name = 'customers';
END;
```

#### Dimension and fact table pattern

This pattern updates dimension tables before loading fact tables to maintain referential integrity:

```sql
BEGIN ATOMIC
  -- Update dimension tables first
  MERGE INTO dim_products AS target
  USING staging_products AS source
  ON target.product_id = source.product_id
  WHEN MATCHED THEN UPDATE SET *
  WHEN NOT MATCHED THEN INSERT *;

  MERGE INTO dim_customers AS target
  USING staging_customers AS source
  ON target.customer_id = source.customer_id
  WHEN MATCHED THEN UPDATE SET *
  WHEN NOT MATCHED THEN INSERT *;

  -- Then load fact table with foreign key references
  INSERT INTO fact_sales
  SELECT s.sale_id, p.product_id, c.customer_id, s.sale_amount, s.sale_date
  FROM staging_sales s
  JOIN dim_products p ON s.product_id = p.product_id
  JOIN dim_customers c ON s.customer_id = c.customer_id;
END;
```

### Error handling

When a statement fails within a [`BEGIN ATOMIC ... END;`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic) block, Azure Databricks rolls back all changes and returns an error message.

Debugging tips:

1. Review the error message to identify which statement failed.
2. Test statements individually outside the transaction block.
3. Add validation checks using [`SIGNAL`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/signal-stmt) to fail with custom error messages.
4. Query transaction history for additional context.
