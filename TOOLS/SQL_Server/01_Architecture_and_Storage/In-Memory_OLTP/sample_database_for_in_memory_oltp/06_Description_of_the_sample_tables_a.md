---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/06_Description_of_the_sample_tables_a"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Description of the sample tables and procedures - Stored procedures added by the sample

[← Description of the sample tables and procedures - Differences between original disk-based and the new memory-optimized tables](<05_Description_of_the_sample_tables_a.md>) · [Performance measurements using the demo workload →](<07_Performance_measurements_using_the.md>) · section 6/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The two key stored procedures for inserting sales order and updating shipping details are as follows:

- `Sales.usp_InsertSalesOrder_inmem`

  - Inserts a new sales order in the database and outputs the `SalesOrderID` for that sales order. As input parameters it takes details for the sales order header, and the line items in the order.

  - Output parameter:

    - *@SalesOrderID* int - the `SalesOrderID` for the sales order that was just inserted

  - Input parameters (required):

    - *@DueDate* **datetime2**
    - *@CustomerID* **int**
    - *@BillToAddressID* **int**
    - *@ShipToAddressID* **int**
    - *@ShipMethodID* **int**
    - *@SalesOrderDetails* `Sales.SalesOrderDetailType_inmem` - table-valued parameter (TVP) that contains the line items of the order

  - Input parameters (optional):

    - *@Status* **tinyint**
    - *@OnlineOrderFlag* **bit**
    - *@PurchaseOrderNumber* **nvarchar(25)**
    - *@AccountNumber* **nvarchar(15)**
    - *@SalesPersonID* **int**
    - *@TerritoryID* **int**
    - *@CreditCardID* **int**
    - *@CreditCardApprovalCode* **varchar(15)**
    - *@CurrencyRateID* **int**
    - *@Comment* **nvarchar(128)**

- `Sales.usp_UpdateSalesOrderShipInfo_inmem`

  - Update the shipping information for a given sales order. This also updates the shipping information for all line items of the sales order.

  - This is a wrapper procedure for the natively compiled stored procedures `Sales.usp_UpdateSalesOrderShipInfo_native` with retry logic to deal with (unexpected) potential conflicts with concurrent transactions updating the same order. For more information, see [retry logic](<../transactions_with_memory_optimized_tables/05_Conflict_detection_and_retry_logic.md#conflict-detection-and-retry-logic>).

- `Sales.usp_UpdateSalesOrderShipInfo_native`

  - This is the natively compiled stored procedure that actually processes the update to the shipping information. It's meant to be called from the wrapper stored procedure `Sales.usp_UpdateSalesOrderShipInfo_inmem`. If the client can deal with failures and implements retry logic, you can call this procedure directly, rather than using the wrapper stored procedure.

The following stored procedure is used for the demo workload.

- `Demo.usp_DemoReset`

  - Resets the demo by emptying and reseeding the `SalesOrderHeader` and `SalesOrderDetail` tables.

The following stored procedures are used for inserting in and deleting from memory-optimized tables while guaranteeing domain and referential integrity.

- `Production.usp_InsertProduct_inmem`
- `Production.usp_DeleteProduct_inmem`
- `Sales.usp_InsertSpecialOffer_inmem`
- `Sales.usp_DeleteSpecialOffer_inmem`
- `Sales.usp_InsertSpecialOfferProduct_inmem`

Finally the following stored procedure is used to verify domain and referential integrity.

1. `dbo.usp_ValidateIntegrity`

   - Optional parameter: *@object_id* - ID of the object to validate integrity for

   - This procedure relies on the tables `dbo.DomainIntegrity`, `dbo.ReferentialIntegrity`, and `dbo.UniqueIntegrity` for the integrity rules that need to be verified - the sample populates these tables based on the check, foreign key, and unique constraints that exist for the original tables in the `AdventureWorks2025` database.

   - It relies on the helper procedures `dbo.usp_GenerateCKCheck`, `dbo.usp_GenerateFKCheck`, and `dbo.GenerateUQCheck` to generate the T-SQL needed for performing the integrity checks.
