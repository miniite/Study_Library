---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/calling_natively_compiled_stored_procedures_f/01_Guidance_points"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/calling-natively-compiled-stored-procedures-from-data-access-applications"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Calling Natively Compiled Stored Procedures from Data Access Applications - Guidance points

[← overview](<_index.md>) · [Using ODBC to Execute a Natively Compiled Stored Procedure →](<02_Using_ODBC_to_Execute_a_Natively_C.md>) · section 1/4 of [Calling Natively Compiled Stored Procedures from Data Access Applications](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Find guidance for calling natively compiled stored procedures from data access applications, with an example that uses the SQL Server Native Client ODBC driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/calling-natively-compiled-stored-procedures-from-data-access-applications](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/calling-natively-compiled-stored-procedures-from-data-access-applications); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Cursors cannot iterate over a natively compiled stored procedure.

- Calling natively compiled stored procedures from CLR modules, by using the context connection, is not supported.

### SqlClient

- For SqlClient, there is no distinction between *prepared* and *direct* execution. Execute stored procedures with SqlCommand with `CommandType = CommandType.StoredProcedure`.

- SqlClient does not support prepared RPC procedure calls.

- SqlClient does not support the retrieval of schema-only information (metadata discovery) about the result sets returned by a natively compiled stored procedure (`CommandType.SchemaOnly`).
  - Instead, use [sp_describe_first_result_set &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-describe-first-result-set-transact-sql).

### Microsoft ODBC Driver for SQL Server (MSODBCSQL)  

- Versions of SQL Server Native Client prior to SQL Server 2012 (11.x) do not support the retrieval of schema-only information (metadata discovery) about the result sets returned by a natively compiled stored procedure.
- Instead, use [sp_describe_first_result_set &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-describe-first-result-set-transact-sql).
- This sample was originally written for the SQL Server Native Client (sqlncli.h) but has been updated to use the Microsoft ODBC Driver for SQL Server (MSODBCSQL). [SQL Server Native Client](https://learn.microsoft.com/en-us/sql/relational-databases/native-client/sql-server-native-client) (SNAC) isn't shipped with: - SQL Server 2022 (16.x) and later versions - SQL Server Management Studio 19 and later versions The SQL Server Native Client (SQLNCLI or SQLNCLI11) and the legacy Microsoft OLE DB Provider for SQL Server (SQLOLEDB) aren't recommended for new application development. For new projects, use one of the following drivers: - [Microsoft ODBC Driver for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/microsoft-odbc-driver-for-sql-server) - [Microsoft OLE DB Driver for SQL Server](https://learn.microsoft.com/en-us/sql/connect/oledb/oledb-driver-for-sql-server) For SQLNCLI that ships as a component of SQL Server Database Engine (versions 2012 through 2019), see this [Support Lifecycle exception](https://learn.microsoft.com/en-us/sql/relational-databases/native-client/applications/support-policies-for-sql-server-native-client#support-lifecycle-exception).

### ODBC

The following recommendations apply to calls of natively compiled stored procedure using the ODBC driver in SQL Server Native Client.

*Call one time:* The most efficient way to call a stored procedure once is to issue a direct RPC call using **SQLExecDirect** and ODBC CALL clauses. Do not use the Transact-SQL **EXECUTE** statement. If a stored procedure is called more than once, prepared execution is more efficient.

*Call many times:* The most efficient way to call a SQL Server stored procedure more than once is through prepared RPC procedure calls. Prepared RPC calls are performed as follows using the ODBC driver in SQL Server Native Client:

1. Open a connection to the database.
2. Bind the parameters by using **SQLBindParameter**.
3. Prepare the procedure call by using **SQLPrepare**.
4. Execute the stored procedure multiple times by using **SQLExecute**.

#### C code for ODBC

The following C code fragment shows prepared execution of a stored procedure to add line items to an order. **SQLPrepare** is called only once. And **SQLExecute** is called multiple times, once for each procedure execution.

```cpp
// Bind parameters
// 1 - OrdNo
SQLRETURN returnCode = SQLBindParameter(
                     hstmt, 1, SQL_PARAM_INPUT, SQL_C_LONG, SQL_INTEGER, 10, 0,
                     &order.OrdNo, sizeof(SQLINTEGER), NULL);
if (returnCode != SQL_SUCCESS && returnCode != SQL_SUCCESS_WITH_INFO) {
   ODBCError(henv, hdbc, hstmt, NULL, true);
   exit(-1);
}

// 2, 3, 4 - ItemNo, ProdCode, Qty
...

// Prepare stored procedure
returnCode = SQLPrepare(hstmt, (SQLTCHAR *) _T("{call ItemInsert(?, ?, ?, ?)}"),
                        SQL_NTS);

for (unsigned int i = 0; i < order.ItemCount; i++) {
   ItemNo = order.ItemNo[i];
   ProdCode = order.ProdCode[i];
   Qty = order.Qty[i];

   // Execute stored procedure
   returnCode = SQLExecute(hstmt);
   if (returnCode != SQL_SUCCESS && returnCode != SQL_SUCCESS_WITH_INFO) {
      ODBCError(henv, hdbc, hstmt, NULL, true);
      exit(-1);
   }
}
```
