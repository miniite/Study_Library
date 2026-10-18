---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transaction_modes/02_Interactive_transactions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction modes - Interactive transactions

[← Non-interactive transactions](<01_Non_interactive_transactions.md>) · [Additional resources →](<03_Additional_resources.md>) · section 2/3 of [Transaction modes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Transactions on Azure Databricks support two modes: non-interactive (`BEGIN ATOMIC`) for automatic commit/rollback in jobs, and interactive (`BEGIN TRANSACTION`) for manual control in SQL editors and JDBC clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes](https://learn.microsoft.com/en-us/azure/databricks/transactions/transaction-modes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Interactive transactions give you explicit control over transaction boundaries. You manually begin a transaction, run statements, and explicitly [commit](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-commit) or [roll back](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback).

**Supported compute**: [SQL warehouses](<../../18_Compute/sql_warehouse.md>) only.

**Supported syntax**: SQL only.

### Syntax

To commit:

```sql
BEGIN TRANSACTION;
statement1;
statement2;
COMMIT;
```

To roll back:

```sql
BEGIN TRANSACTION;
statement1;
statement2;
ROLLBACK;
```

### Validate before committing

Use interactive transactions to validate results before committing:

```sql
BEGIN TRANSACTION;

-- Load staging data
INSERT INTO staging_customers
SELECT * FROM external_customers
WHERE load_date = current_date();

-- Validate and commit or rollback
BEGIN
  DECLARE duplicate_count INT;
  SET duplicate_count = (
    SELECT COUNT(*) FROM (
      SELECT customer_id, COUNT(*) as cnt
      FROM staging_customers
      WHERE load_date = current_date()
      GROUP BY customer_id
      HAVING COUNT(*) > 1
    )
  );

  IF duplicate_count > 0 THEN
    ROLLBACK;
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Duplicate customers found in staging data';
  ELSE
    MERGE INTO customers AS target
    USING staging_customers AS source
    ON target.customer_id = source.customer_id
    WHEN MATCHED THEN UPDATE SET *
    WHEN NOT MATCHED THEN INSERT *;
    COMMIT;
  END IF;
END;
```

### Explicit rollback

Roll back a transaction when validation fails or business logic requires discarding changes:

```sql
BEGIN TRANSACTION;

UPDATE inventory
SET quantity = quantity - 50
WHERE product_id = 2001;

-- Check if quantity would go negative
BEGIN
  DECLARE new_quantity INT;
  SET new_quantity = (SELECT quantity FROM inventory WHERE product_id = 2001);

  IF new_quantity < 0 THEN
    ROLLBACK;
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient inventory for product 2001';
  ELSE
    COMMIT;
  END IF;
END;
```

### Use with JDBC

The JDBC driver supports running DML statements using `executeUpdate()` within transactions. For a list of supported DML statements, see [Supported operations](<../transactions/03_Supported_operations.md#supported-operations>).

JDBC clients use interactive transactions by disabling auto-commit mode:

```java
Connection conn = DriverManager.getConnection(jdbcUrl, properties);

try {
    conn.setAutoCommit(false);  // Start transaction mode
    Statement stmt = conn.createStatement();

    stmt.executeUpdate("INSERT INTO accounts (account_id, balance) VALUES (1001, 5000)");
    stmt.executeUpdate("UPDATE accounts SET balance = balance - 100 WHERE account_id = 1001");

    conn.commit();  // Commit the transaction

} catch (SQLException e) {
    conn.rollback();  // Roll back on error
    throw e;
} finally {
    conn.close();
}
```

#### Unsupported JDBC operations

The following JDBC operations are not supported within interactive transactions:

| Category | Not supported |
| --- | --- |
| Catalog or schema switching | `Connection.setCatalog()` and `Connection.setSchema()` |
| Session configuration changes | `Connection.setClientInfo()` for session-level properties such as `TIMEZONE` and `ANSI_MODE` |
| All DatabaseMetaData (all protocols) | All `DatabaseMetaData.*` methods |
| PreparedStatement metadata | `PreparedStatement.getMetaData()` |
| Stored procedures | `CALL procedure_name()` |

### Use with ODBC

The ODBC driver supports running DML statements using `SQLExecute()` and `SQLExecDirect()` within transactions. For a list of supported DML statements, see [Supported operations](<../transactions/03_Supported_operations.md#supported-operations>).

ODBC clients can use interactive transactions with the Azure Databricks ODBC driver using standard ODBC transaction management functions.

Note

You must turn off `AutoCommit` to use transactions. To turn off `AutoCommit` at runtime, set `UseNativeQuery` to `1`. See [ANSI SQL-92 query support in ODBC](<../../23_Developers/capability.md#odbc-ansi>).

#### Unsupported ODBC operations

The following ODBC operations are not supported within interactive transactions:

| Category | Not supported |
| --- | --- |
| All catalog functions | `SQLTables`, `SQLColumns`, `SQLStatistics`, `SQLSpecialColumns`, `SQLPrimaryKeys`, `SQLForeignKeys`, `SQLTablePrivileges`, `SQLColumnPrivileges`, `SQLProcedures`, `SQLProcedureColumns` |
| Setting connection attributes | Catalog switching, isolation level changes, and access mode changes using `SQLSetConnectAttr()` |
| SQL translation | `SQLNativeSql` |

### Use with the Databricks SQL Connector for Python

The Databricks SQL Connector for Python supports running DML statements using `cursor.execute()` within transactions. For a list of supported DML statements, see [Supported operations](<../transactions/03_Supported_operations.md#supported-operations>).

Python applications can use interactive transactions with the [Databricks SQL Connector for Python](<../../23_Developers/python_sql_connector/_index.md>) by setting `autocommit=False`:

```python
from databricks import sql

with sql.connect(
    server_hostname="dbc-a1b2345c-d6e7.cloud.databricks.com",
    http_path="sql/1.0/warehouses/abc123def456",
    access_token="your-access-token",
    autocommit=False
) as connection:
    with connection.cursor() as cursor:
        cursor.execute("INSERT INTO accounts (account_id, balance) VALUES (1001, 5000)")
        cursor.execute("UPDATE accounts SET balance = balance - 100 WHERE account_id = 1001")
        connection.commit()
```

#### Unsupported Python connector operations

The following Python connector operations are not supported within interactive transactions:

| Category | Not supported |
| --- | --- |
| All metadata | `cursor.catalogs()`, `cursor.schemas()`, `cursor.tables()`, `cursor.columns()` |

### Driver limitations for interactive transactions

The following limitations apply to all drivers when using interactive transactions.

Metadata operations are not supported inside interactive transactions. The following operations might fail within a transaction regardless of the driver or protocol:

| Driver/Protocol | Type | Methods |
| --- | --- | --- |
| JDBC | `DatabaseMetaData` | `getCatalogs()`, `getSchemas()`, `getTables()`, `getColumns()`, `getTypeInfo()` |
| ODBC | Catalog functions | `SQLTables`, `SQLColumns`, `SQLGetTypeInfo` |
| Python connector | Metadata methods | `cursor.catalogs()`, `cursor.schemas()`, `cursor.tables()`, `cursor.columns()` |
| SQL | Metadata commands | `SHOW TABLES` and `SHOW DATABASES` |

Databricks recommends that you run these metadata operations outside of transactions.

Warning

Running transactions on multiple threads on a single driver connection object leads to undefined behavior. Run only one transaction at a time on each connection object.

### Isolation behavior

Uncommitted changes in an interactive transaction are only visible to your session. Changes are only visible to other sessions after you run `COMMIT;`.

Note

Interactive transactions use more conservative conflict detection than non-interactive transactions and can conflict at the table level (except for unconditional appends). For row-level conflict detection, use non-interactive transactions ([`BEGIN ATOMIC ... END;`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic)).

1. To verify isolation, create the sample table if it doesn't exist:

```sql
CREATE TABLE IF NOT EXISTS sample_accounts (
  id INT,
  account_name STRING,
  balance DECIMAL(10,2)
) USING DELTA
TBLPROPERTIES ('delta.feature.catalogManaged' = 'supported');
```

1. In that same [session](<../../09_Data_warehousing/sessions.md>), start a transaction and make a change:

   ```sql
   BEGIN TRANSACTION;
   INSERT INTO sample_accounts VALUES (10, 'Test', 100.00);
   ```
2. In a separate SQL Editor tab or notebook session (not a new cell in the same notebook), query the table:

   ```sql
   -- Run this in the SECOND session
   SELECT * FROM sample_accounts WHERE id = 10;
   ```

   This returns 0 rows because the uncommitted change is not visible outside your first session.
3. Return to your first session and commit:

   ```sql
   COMMIT;
   ```
4. Query from the second session again:

   ```sql
   -- Run this in the SECOND session
   SELECT * FROM sample_accounts WHERE id = 10;
   ```

   The row is visible because the transaction has been committed.

This isolation prevents other users from reading data that might be rolled back.

## Choose a transaction mode

| Scenario | Recommended mode |
| --- | --- |
| Scheduled ETL jobs | Non-interactive: automatic commit or rollback simplifies error handling |
| Fixed statement sequences | Non-interactive: simpler syntax, no manual commit needed |
| Data validation before commit | Interactive: inspect results and decide whether to commit |
| JDBC applications needing manual control | Interactive: standard database transaction patterns |
