---
id: "TOOLS/Databricks/MS_Learn/23_Developers/example/04_Example_Use_transactions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run queries using the JDBC driver - Example: Use transactions

[← Example: Query geospatial data](<03_Example_Query_geospatial_data.md>) · [overview ↑](<_index.md>) · section 4/4 of [Run queries using the JDBC driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - See examples of how to run queries using the Databricks JDBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/example](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Multi-statement transactions](<../../21_Tables/transactions/_index.md>) group multiple SQL statements into a single atomic unit. All statements succeed together or fail together. Tables must have [catalog commits](<../../21_Tables/catalog_commits.md>) enabled.

The following example transfers funds between two accounts. Both UPDATE statements run as a single atomic unit. If either fails, the rollback prevents partial updates.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;
import java.sql.SQLException;

public class DatabricksTransactionExample {

    public static void main(String[] args) {

        String jdbcUrl = "jdbc:databricks://dbc-a1b2345c-d6e7.cloud.databricks.com/default;" +
                         "transportMode=http;" +
                         "ssl=1;" +
                         "AuthMech=3;" +
                         "httpPath=sql/1.0/warehouses/abc123def456;" +
                         "uid=token;" +
                         "pwd=your-access-token";

        try (Connection connection = DriverManager.getConnection(jdbcUrl);
             Statement stmt = connection.createStatement()) {

            connection.setAutoCommit(false);

            try {
                stmt.executeUpdate(
                    "UPDATE accounts SET balance = balance - 100.00 WHERE account_id = 'ACC001'");
                stmt.executeUpdate(
                    "UPDATE accounts SET balance = balance + 100.00 WHERE account_id = 'ACC002'");
                stmt.executeUpdate(
                    "INSERT INTO audit_log VALUES ('ACC001', 'ACC002', 100.00, current_timestamp())");

                connection.commit();

            } catch (SQLException e) {
                connection.rollback();
                throw e;
            }

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

When using transactions with JDBC:

- Call `commit()` or `rollback()` explicitly before closing connections.
- Prefer JDBC methods (`setAutoCommit()`, `commit()`, `rollback()`) over SQL commands for portability.
- Do not share a single connection across multiple threads—create a separate connection for each thread.

For more information about transactions, see [Transactions](<../../21_Tables/transactions/_index.md>).
