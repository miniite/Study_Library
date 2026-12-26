# DP-800 questions: Design and develop database solutions

Built from the files in `Ref/`, which are unchanged. The sources are third-party sites and none is verified as official Microsoft material.
Blocks marked PARTIAL and the summary tables do not have the full question and options. Check any "Verify" note before relying on an answer.
Starttest Q25, Q27, Q28, Q35, Q37 and Q43 have dropdown selections inferred from the rationale or an earlier summary. Starttest Q48 has an answer-key conflict: the screen marks A, the rationale describes C.
"My attempt" is the result recorded for your Udemy attempt, with the option you picked where it was wrong.

## Topics

| Topic | Question blocks | Summary-only |
|---|---|---|
| [1. Schema design, constraints and sequences](#1-schema-design-constraints-and-sequences) | 7 | 2 |
| [2. Table types: temporal, ledger, memory-optimized, external](#2-table-types-temporal-ledger-memory-optimized-external) | 2 | 1 |
| [3. Graph tables](#3-graph-tables) | 2 | 1 |
| [4. Functions, views and table-valued functions](#4-functions-views-and-table-valued-functions) | 10 | 2 |
| [5. Stored procedures and error handling](#5-stored-procedures-and-error-handling) | 3 | 1 |
| [6. Triggers, change tracking and CDC](#6-triggers-change-tracking-and-cdc) | 5 | 5 |
| [7. T-SQL querying: JSON, regex, window functions and CTEs](#7-t-sql-querying-json-regex-window-functions-and-ctes) | 19 | 9 |
| [8. Copilot and AI-assisted development tools](#8-copilot-and-ai-assisted-development-tools) | 11 | 5 |

## 1. Schema design, constraints and sequences

#### 105. Udemy Set 1, Q19

**Question**

You are designing an Azure SQL Database to store sales order data. You need to implement a table called SalesOrderDetail with the following business rules: - Each row must be uniquely identified by a combination of OrderID and LineNumber.- The ProductID column must reference valid products in the Product table.- The Quantity column must always contain a value greater than zero.- The DiscountPercent column should automatically store 0 if no value is provided during an INSERT. Which Transact-SQL statement correctly implements all four business rules?

**Correct answer:** CREATE TABLE SalesOrderDetail ( OrderID INT NOT NULL, LineNumber INT NOT NULL, ProductID INT NOT NULL, Quantity INT NOT NULL, DiscountPercent DECIMAL(5,2) NOT NULL DEFAULT 0, CONSTRAINT PK_SalesOrderDetail PRIMARY KEY (OrderID, LineNumber), CONSTRAINT FK_SalesOrderDetail_Product FOREIGN KEY (ProductID) REFERENCES Product(ProductID), CONSTRAINT CHK_Quantity CHECK (Quantity &gt; 0));

**Explanation (correct option):** This statement defines a composite PRIMARY KEY on (OrderID, LineNumber) to enforce unique row identification, a FOREIGN KEY on ProductID to enforce referential integrity with the Product table, a CHECK constraint ensuring Quantity &gt; 0, and a DEFAULT of 0 on DiscountPercent declared as NOT NULL — all four business rules are satisfied precisely.

**Overall explanation:** Each stated business rule maps to a specific constraint type, and a correct answer has to satisfy all of them simultaneously. A composite primary key over the two identifying columns enforces uniqueness and prevents nulls, while a foreign key to the product table enforces referential integrity. A check constraint validates the value range, and the operator matters because a greater-than-or-equal comparison would admit a value the rule forbids. A default supplies a value only when the column is omitted from an insert, so it must be paired with a not null declaration to guarantee that a value is always stored. Reading the operator and the null handling carefully is what separates a fully compliant statement from a nearly correct one.

*Domain (Udemy):* Design and implement database objects

*My attempt:* Incorrect. Picked: CREATE TABLE SalesOrderDetail ( OrderID INT NOT NULL, LineNumber INT NOT NULL, ProductID INT NOT NULL, Quantity INT NOT …

#### 148. Udemy Set 3, Q12

**Question**

You are a data engineer using a SQL database in Microsoft Fabric. You need a sequence object named dbo.OrderIDSequence that generates order identifiers starting at 1000, increasing by 5 each time, and never exceeding 9999. When the maximum is reached the sequence must return to its starting point and continue issuing values rather than raising an error. Which statement creates this sequence?

CREATE SEQUENCE dbo.OrderIDSequence

AS INT

START WITH 1000

INCREMENT BY 5

**Correct answer:** CREATE SEQUENCE dbo.OrderIDSequence

**Explanation (correct option):** The start, increment, and bounds match the stated rules, and CYCLE instructs the engine to restart at the minimum value instead of raising an error at the ceiling. Setting the minimum equal to the start value ensures the restart returns to 1000.

**Overall explanation:** A sequence is a schema-scoped object that produces values independently of any table, and its behaviour is fully determined by the clauses supplied at creation. START WITH sets the first value issued, INCREMENT BY sets the step, and MINVALUE and MAXVALUE bound the range the object may occupy. The cycle setting decides what happens at the boundary: cycling restarts from the minimum for an ascending sequence, while the non-cycling default raises an error once the range is exhausted. Omitting an explicit maximum silently defers to the limit of the declared data type, which is a common source of unintended behaviour.

*Domain (Udemy):* Design and implement database objects

*My attempt:* Incorrect.

#### 151. Udemy Set 3, Q15

**Question**

A SQL database in Microsoft Fabric already contains a sequence object named dbo.OrderSequence. You need new rows inserted into dbo.Orders to receive the next sequence value automatically when the application's INSERT statement does not supply an OrderID, while still allowing an existing OrderID to be supplied explicitly during a data migration. Which approach should you use?

**Correct answer:** Add a DEFAULT constraint on the OrderID column that calls NEXT VALUE FOR dbo.OrderSequence.

**Explanation (correct option):** A default constraint supplies the next sequence value only when the INSERT statement omits the column, which is exactly the required behaviour. An explicit value provided during migration overrides the default with no additional configuration.

**Overall explanation:** Sequences are deliberately decoupled from tables, which is what allows the same generator to feed several tables or to be called before an insert takes place. Binding one to a column is done with a default constraint whose expression calls NEXT VALUE FOR against the sequence. Because a default only fires when the column is absent from the INSERT column list, explicit values continue to be accepted, which is the behaviour a migration needs and which an identity column makes awkward. Sequence values are also allocated outside the scope of the surrounding transaction, so a rollback consumes numbers permanently and gaps are expected rather than a defect. Understanding both the binding mechanism and the gap behaviour is required for correct key design.

*Domain (Udemy):* Design and implement database objects

*My attempt:* Incorrect. Picked: Create an AFTER INSERT trigger that updates OrderID with the next sequence value.

#### Starttest Q22 (starttest.com, ITD version)

**Question**

You have an Azure SQL database for a retail application. The database contains the following tables: dbo.Customer, which has CustomerID as the primary key; dbo.SalesOrder, which has a required CustomerID column. Existing data has been cleaned so that every sales order references a valid customer, and a customer can have multiple sales orders. You need to prevent future orphaned sales orders when rows are inserted, updated, or deleted. What statement should you run?

**Options**

- A. ALTER TABLE dbo.SalesOrder ADD CONSTRAINT UQ_SalesOrder_CustomerID UNIQUE (CustomerID);
- B. CREATE INDEX IX_SalesOrder_CustomerID ON dbo.SalesOrder(CustomerID);
- C. ALTER TABLE dbo.SalesOrder ADD CONSTRAINT CK_SalesOrder_CustomerID CHECK (CustomerID > 0);
- D. ALTER TABLE dbo.SalesOrder ADD CONSTRAINT FK_SalesOrder_Customer FOREIGN KEY (CustomerID) REFERENCES dbo.Customer(CustomerID);

**Correct answer:** D

**Rationale (shown on screen):** The correct statement adds a foreign key from dbo.SalesOrder.CustomerID to dbo.Customer.CustomerID, which prevents future sales orders from referencing customers that do not exist and prevents customer changes that would leave related orders orphaned. Creating an index can improve lookup performance but does not enforce referential integrity. A unique constraint would prevent a customer from having multiple orders, which conflicts with the scenario, and a check constraint can validate only a local expression; it cannot confirm that the customer exists in another table.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.1 Design and implement database objects.

#### Starttest Q23 (starttest.com, ITD version)

**Question**

You have an e-commerce product catalog. Each product has fixed fields for name, price, and category. Products also have category-specific attributes that vary by category. You need to design the table storage. The solution must meet the following requirements: support filtering and sorting by the fixed fields; add new category-specific attributes without changing the table schema; avoid duplicating fixed fields across category-specific tables. Which design should you use?

**Options**

- A. Define one JSON column that stores both the fixed fields and the category-specific attributes.
- B. Define one table per product category and duplicate the fixed fields in each table.
- C. Define typed columns for the fixed fields and a JSON column for the category-specific attributes.
- D. Define typed columns for the fixed fields and nullable columns for all category-specific attributes.

**Correct answer:** C

**Rationale (shown on screen):** The correct answer stores predictable product fields as typed relational columns and variable category-specific attributes in a JSON column, which supports both structured data access and flexible attributes without frequent schema changes. Nullable columns for every possible attribute would create a sparse and difficult-to-maintain table. One table per category would duplicate fixed fields and complicate cross-category queries. Storing all data in one JSON column would lose the benefits of typed columns for fields that are common to every product.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 1.1 Design and implement database objects.

#### Starttest Q70 (second set, on-screen Q39) - PARTIAL

**Question (summary only):** Shared invoice numbering

**Correct answer:** B, a sequence.

**Rationale (from study guide):** A sequence is independent of any table, so both invoice tables can use it, and the application can fetch the next value before validation and insert; unused numbers are allowed. An identity column is tied to one table, a check constraint validates without generating, and a unique constraint prevents duplicates without generating values.

Verify this: question stem and options not transcribed.

#### Starttest Q73 (second set, on-screen Q44) - PARTIAL

**Question (summary only):** ReviewQueue constraints

**Correct answers:** `CHECK (Rating BETWEEN ...)` on Rating (the range is not confirmed: 0 to 5 or 1 to 5); `DEFAULT (0)` on HelpfulVotes.

**Rationale (from study guide):** CHECK (HelpfulVotes >= 0) validates but does not populate omitted values; DEFAULT (1) is the wrong value; DEFAULT (N'Pending') is the wrong data type for an integer column.

Open flag: Rating range unconfirmed. Question stem and placements not transcribed.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 79 | certlibrary Q1 | Ingestion pipeline with malformed JSON and duplicate payloads (question text not captured) | DE: unique index on a hash of the payload and a check constraint validating JSON | Question text not captured |
| - | examtopics Q14 | Ensure Owner is never NULL for future rows | B: check constraint | 100% community vote |

## 2. Table types: temporal, ledger, memory-optimized, external

#### 88. Udemy Set 1, Q2

**Question**

A financial services company uses a SQL database in Microsoft Fabric. They need to track all changes made to a customer account balance table over time so that auditors can query the exact state of any account balance as it existed on any given date in the past. The solution must automatically maintain historical records without requiring custom application logic. Which type of specialized table should you implement?

**Correct answer:** A temporal table configured with SYSTEM_TIME versioning to automatically capture and retain historical row versions with valid time periods.

**Explanation (correct option):** A system-versioned temporal table automatically maintains a history table that stores previous row versions along with their valid time periods (SysStartTime and SysEndTime). Auditors can use the FOR SYSTEM_TIME AS OF clause to query the exact state of any account balance at any point in the past, with no custom application logic required.

**Overall explanation:** A system-versioned temporal table is the built-in answer when history must be retained automatically and queried as of a point in time. The engine adds period columns recording when each row version became current and when it ceased to be current, and it moves superseded versions into an associated history table on every update or delete. Auditors then query the table with a temporal clause naming a date, and the engine transparently resolves the result from the current and history data. Because the mechanism lives in the engine, no application logic, trigger, or scheduled snapshot process is required. Temporal tables address time travel specifically, which distinguishes them from ledger tables whose purpose is cryptographic tamper evidence.

*Domain (Udemy):* Design and implement database objects

*My attempt:* Incorrect. Picked: A ledger table configured with LEDGER = ON to provide cryptographic verification of all historical changes to the …

#### 156. Udemy Set 3, Q20

**Question**

An order intake table in SQL Server receives extremely high concurrent insert rates from many sessions, and monitoring shows that latch contention on the last page of the clustered index is the dominant wait. The rows are short-lived and are moved to a reporting table within minutes. Which table design should be considered?

**Correct answer:** Implement the intake table as a memory-optimized table with a hash index on the insert key.

**Explanation (correct option):** Memory-optimized tables use a lock-free and latch-free structure, which removes the page-level contention that is dominating the workload. A hash index suits the point lookups used when rows are subsequently moved out.

**Overall explanation:** Last-page contention arises when many sessions insert into an ever-increasing key, so every insert targets the same page and sessions queue on its latch. Adding indexes or partitioning by a value that is identical for all current rows does not disperse that hot spot. Memory-optimized tables use an entirely different engine that maintains rows in structures requiring no latches or locks, which removes the contention rather than distributing it. They fit this workload particularly well because the data is short-lived and quickly moved elsewhere, so durability and memory footprint are manageable. Choosing among specialized table types according to the specific bottleneck observed is the design skill being assessed.

*Domain (Udemy):* Design and implement database objects

*My attempt:* Incorrect. Picked: Partition the table by order date to spread inserts across partitions.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 67 | starttest Q67 | Specialised table types | ProvenanceEvents append-only ledger; SensorArchive external; RelationshipModel graph node and edge |  |

## 3. Graph tables

#### 142. Udemy Set 3, Q6

**Question**

A fraud analysis team models accounts as node tables and money movements as a Transfers edge table in Azure SQL Database. Analysts need to find funds that reach a flagged account through a chain of intermediate accounts, where the number of hops is not known in advance and may be anywhere from two to six. Which querying approach should be used?

**Correct answer:** Use the SHORTEST_PATH function with a recursive edge pattern and an occurrence quantifier, and project the traversed path with the aggregate path functions.

**Explanation (correct option):** A recursive pattern with a quantifier lets one expression match chains of varying length up to a bound. The path aggregate functions then return the sequence of nodes traversed so the chain can be inspected.

**Overall explanation:** Fixed MATCH patterns describe a shape of a known size and are the right tool when the number of hops is part of the question. Variable-length traversal is a different problem and is expressed with the shortest path capability, where an edge pattern is written recursively and followed by a quantifier that bounds how many times it may repeat. The engine then explores paths of each permitted length from the starting node and returns the shortest qualifying route to each reachable node. Because the result is a path rather than a single row, the values along it are projected using the path aggregate functions inside the SELECT list. Bounding the quantifier matters in practice, since an unbounded search over a dense transfer graph can expand very quickly.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: Replace the graph tables with a self-referencing rowstore table and a nested loop in application code.

#### 160. Udemy Set 3, Q24

**Question**

You have an Employee node table, a Department node table, and a WorksIn edge table in Azure SQL Database. You need a query that returns pairs of employees who work in the same department, together with the department name, using the MATCH operator. Which expression correctly forms the pattern?

**Correct answer:** MATCH(e1-(w1)-&gt;d&lt;-(w2)-e2) with two aliases of the WorksIn edge table and a filter excluding the case where both employees are the same row.

**Explanation (correct option):** Aliasing the edge table twice lets each traversal bind to a separate WorksIn row while both arrive at the same department node. Adding a predicate that the two employee keys differ removes the trivial self-pairing.

**Overall explanation:** The MATCH operator expresses a traversal as an ASCII-art pattern in which arrows point from one node table alias through a named edge alias to another node alias. Finding two entities that share a relationship to a common node requires two separate hops into that node, which means the edge table must appear twice under different aliases so each hop binds to its own edge row. All aliases used in the pattern must also appear in the FROM clause, and the pattern itself is placed in the WHERE clause. A predicate comparing the two node keys is needed to discard the pairing of a row with itself, and a further inequality can be used to return each pair only once. Recognizing that shared-neighbour patterns need duplicated edge aliases is the central skill.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: MATCH(e1-&gt;d-&gt;e2) written without naming the edge table.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| - | examtopics Q4 | Graph query for people reachable by two Knows edges | D | 100% community vote |

## 4. Functions, views and table-valued functions

#### 104. Udemy Set 1, Q18

**Question**

You are a data engineer working in Microsoft Fabric. You need to create a reusable view in a SQL database in Microsoft Fabric that joins the Sales table and the Customers table, returning only customers who have made at least one purchase. The view must be queryable by downstream reporting clients without exposing the underlying table structures. Which T-SQL statement correctly creates this view?

**Correct answer:** CREATE VIEW SalesCustomerView ASSELECT c.CustomerID, c.CustomerName, s.SaleAmountFROM Customers cINNER JOIN Sales s ON c.CustomerID = s.CustomerID;

**Explanation (correct option):** Using CREATE VIEW with an INNER JOIN ensures that only customers who have matching records in the Sales table (i.e., customers who made at least one purchase) are returned. This standard T-SQL syntax is fully supported in the database, and the view can be queried by reporting clients without exposing the underlying table structures.

**Overall explanation:** A view is the appropriate object for encapsulating a join that downstream consumers should query without knowing the underlying structure. It stores only a query definition, so each time it is selected from it reflects the current contents of the base tables rather than a snapshot. An inner join between the customer and sales tables naturally restricts the result to customers with at least one matching order, which satisfies the business rule without an additional filter. Downstream tools connect to the view exactly as they would to a table, and permissions can be granted on the view alone so the base tables need not be exposed. Creating a physical table from a select statement would freeze the data and defeat both the freshness and the abstraction goals.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Correct.

#### 113. Udemy Set 2, Q2

**Question**

You are a data engineer at a retail company using a SQL database in Microsoft Fabric. Reporting teams repeatedly write the same filter logic against the SalesTransaction table. You need to create a reusable object that accepts a start date and an end date as parameters, returns the matching transaction rows with two derived columns for tax amount and net revenue, and can be referenced in the FROM clause of a query and joined to the DimProduct table. The object must consist of a single SELECT statement so the query optimizer can expand its definition into the calling query. Which type of object should you create?

**Correct answer:** An inline table-valued function that accepts the start date and end date and returns a single SELECT statement containing the transaction rows and the two derived columns.

**Explanation (correct option):** An inline table-valued function is defined as one SELECT statement with parameters, returns a rowset, and can be referenced in a FROM clause and joined like a table. Because the optimizer expands the function definition into the calling query, it also avoids the estimation problems associated with multi-statement alternatives.

**Overall explanation:** An inline table-valued function is the programmability object designed for a parameterized rowset that behaves like a table. It is written as a single RETURN statement containing one SELECT, so it accepts the start and end date parameters, projects the derived tax amount and net revenue columns, and can be joined to dimension tables directly in the FROM clause. The optimizer inlines the function body into the calling statement, which produces a single execution plan and accurate cardinality estimates. Scalar functions return one value, stored procedures cannot appear in a FROM clause, and views accept no parameters, so none of them satisfy the combination of parameterization and joinability. Understanding which programmability object supports parameters and set-based results is a core SQL database in Microsoft Fabric design skill.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect. Picked: A stored procedure that accepts the start date and end date and returns the transaction rows with a SELECT statement.

#### 132. Udemy Set 2, Q21

**Question**

A data engineer at a retail company is working in Microsoft Fabric and needs to implement a reusable calculation in a SQL database in Microsoft Fabric. The engineer must create a scalar function that accepts an integer parameter representing a product's base price in cents and returns the price formatted as a decimal value in dollars (e.g., an input of 1999 returns 19.99). The function will be called frequently within SELECT statements across multiple reports. Which T-SQL statement correctly creates this scalar function in the database?

**Correct answer:** CREATE FUNCTION dbo.ConvertCentsToDollars (@PriceCents INT)RETURNS DECIMAL(10, 2)ASBEGIN RETURN CAST(@PriceCents AS DECIMAL(10, 2)) / 100;END

**Explanation (correct option):** Casting the integer input to DECIMAL(10, 2) before the division makes the expression a decimal division, so the fractional part is preserved. An input of 1999 yields 19.99, matching the declared return type of DECIMAL(10, 2), and the object is correctly created as a scalar function so it can be called from a SELECT list.

**Overall explanation:** Scalar functions encapsulate a calculation so that it can be reused across many queries with consistent results. The subtle issue in a currency conversion of this kind is integer division: dividing one integer by another discards the fractional part before any decimal formatting is applied. Casting the input to a decimal type with the required scale before the division ensures the fractional component is preserved and the returned value carries two decimal places. Declaring the return type to match that precision keeps the result stable regardless of how the caller consumes it. Being deliberate about type conversion order is what makes an apparently simple calculation correct.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect. Picked: CREATE FUNCTION dbo.ConvertCentsToDollars (@PriceCents INT)RETURNS DECIMAL(10, 2)ASBEGIN DECLARE @Result DECIMAL(10, …

#### 134. Udemy Set 2, Q23

**Question**

You are a data engineer at a retail company using a SQL database in Microsoft Fabric. You need to build a reusable object that returns a rowset of monthly sales summaries for a supplied fiscal year. The logic cannot be expressed as a single SELECT statement: it must first load candidate rows into a table variable, apply several conditional UPDATE statements that adjust figures for returns and supplier rebates, and only then return the finished rows. The object must still be referenced in a FROM clause and joined to other tables. Which type of object should you create?

**Correct answer:** A multi-statement table-valued function that declares a table variable, populates and adjusts it with procedural statements, and returns the table variable.

**Explanation (correct option):** A multi-statement table-valued function declares an explicitly defined return table, allows several procedural statements to populate and modify it, and still exposes its result in a FROM clause. This is the only function type that supports staged logic while remaining joinable.

**Overall explanation:** A multi-statement table-valued function is chosen when a parameterized rowset requires more than one statement to produce. Its body declares a return table with an explicit column list, then uses procedural statements such as INSERT and UPDATE to build and refine the rows before RETURN hands the table back to the caller. Because it still returns a table, it can appear in a FROM clause and be joined like any other rowset. The trade-off is that the optimizer cannot expand it into the calling query, so cardinality estimates are less accurate than with an inline function and the object should be reserved for logic that genuinely cannot be written as one SELECT. Recognizing when staged logic forces the multi-statement form is the distinguishing skill here.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect. Picked: An inline table-valued function with a single RETURN SELECT statement.

#### Starttest Q24 (starttest.com, ITD version)

**Question**

You have a table named Sales.Customers. The table stores customer records and includes the following columns: CustomerID, CustomerName, Email, CreditCardNumber, IsActive. You need to create a reusable query object for analysts. The solution must meet the following requirements: return active customer contact information; prevent access to credit card numbers through the exposed object. What should you create?

**Options**

- A. A view that selects CustomerID, CustomerName, and Email without filtering rows
- B. A view that selects all customer columns where IsActive = 1
- C. A view that selects CustomerID, CustomerName, Email, and CreditCardNumber where IsActive = 1
- D. A view that selects CustomerID, CustomerName, and Email where IsActive = 1

**Correct answer:** D

**Rationale (shown on screen):** The correct answer is a view that explicitly selects only the allowed contact columns and filters rows to active customers, because the exposed object must restrict both the columns and rows available to analysts. Selecting all columns would expose CreditCardNumber, and CreditCardNumber directly violates the sensitive-column requirement, while omitting the active-customer filter would allow analysts to query inactive customers.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.2 Implement programmability objects.

#### Starttest Q26 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named Sales.OrderLine. The table stores sales order line items and includes LineAmount, the gross amount before discount, and DiscountPct, the discount as a fractional value. Application queries repeatedly calculate the net amount from these two columns. The calculation is used in SELECT lists and WHERE predicates. You need to centralize the calculation as a reusable object. The solution must meet the following requirements: return one DECIMAL(12,2) value; be referenced directly in expressions and predicates. Which object should you create?

**Options**

- A. A stored procedure that selects the net amount
- B. A scalar function that returns the net amount
- C. A view that exposes the net amount for all rows
- D. An inline table-valued function that returns the net amount

**Correct answer:** B

**Rationale (shown on screen):** The correct answer is a scalar function because it returns a single value of a specified data type and can be used directly in SELECT lists, WHERE predicates, and other expressions. A stored procedure returns result sets or output values but cannot be embedded directly in an expression. An inline table-valued function returns a rowset, not a single scalar value. A view can expose a calculated column for table rows, but it does not provide a reusable scalar expression that can be called directly with values in different predicates.

Screen result: A, C and D marked incorrect; B marked correct. Objective: 1.2 Implement programmability objects.

#### Starttest Q35 (starttest.com, ITD version, partial)

**Question**

You have a SQL database that contains the following tables: sales.OrderLines (OrderID, OrderDate, and other columns cut off at the screen edge), sales.Customers (CustomerKey, ParentCustomerKey, and other columns cut off), and sales.Products (ProductKey, ProductName, and other columns cut off). UnitPrice is recorded when the order is placed. The rest of the scenario text is cut off at the screen edge in the screenshots. You need to create a reusable view for order-line queries. The requirements visible on screen are: return the sold-to customer name; calculate LineAmount by using the recorded unit price; preserve historical order lines if customer status changes (the last requirement is cut off). How should you complete the T-SQL statement? Each correct selection is worth one point.

**Answer area (partial; dropdown selections not captured)**

CREATE VIEW app.vw_OrderLineDetails AS SELECT o.OrderID, o.OrderDate, c.CustomerName AS SoldToCustomerName, p.ProductName, p.Category, o.OrderedQuantity * [dropdown not captured] ... FROM sales.OrderLines AS o INNER JOIN sales.Customers AS c ON [dropdown not captured] INNER JOIN sales.Products AS p ON o.ProductKey = p.ProductKey;

- Unit price dropdown options shown: o.DiscountRate; o.OrderedQuantity; o.UnitPrice; p.CurrentUnitPrice
- Join dropdown options shown: o.ShipToCustomerKey = c.CustomerKey; o.SoldToCustomerKey = c.CustomerKey; o.SoldToCustomerKey = c.CustomerKey AND c.IsActive = 1; o.SoldToCustomerKey = c.ParentCustomerKey

**Correct answers:** o.UnitPrice and o.SoldToCustomerKey = c.CustomerKey. The selected dropdown values are not visible in the captured images, but the rationale confirms both answers.

**Rationale (shown on screen):** The correct completion uses o.UnitPrice because line amounts should use the price recorded at order time rather than the current catalog price, which would change historical calculations. The correct join uses o.SoldToCustomerKey = c.CustomerKey; joining to the ship-to customer produces an incorrect amount, and adding an active-customer condition can exclude historical order lines. Objective: 1.2 Implement programmability objects.

Verify this: the selected dropdown values were not visible in the captured images.

#### Starttest Q68 (second set, on-screen Q36) - PARTIAL

**Question (summary only):** Inline table-valued function completion

**Correct answers:** RETURNS TABLE; CROSS APPLY (call: `CROSS APPLY Sales.GetCustomerOrders(c.CustomerID, 1000.00) AS o`).

**Rationale (from study guide):** An inline table-valued function returns a rowset, and CROSS APPLY invokes it for each customer row, returning only customers with matching orders. A scalar return type cannot return a rowset, a multi-statement function needs a declared return table variable, INNER JOIN does not invoke the function per row, EXEC cannot be a rowset source here, and OUTER APPLY keeps customers with no matches.

Verify this: question stem and full answer area not transcribed.

#### Starttest Q72 (second set, on-screen Q42) - PARTIAL

**Question (summary only):** Reusable rowset with a parameter

**Correct answer:** D, an inline table-valued function.

**Rationale (from study guide):** It accepts a parameter, returns a composable rowset, and needs no return table variable. A multi-statement table-valued function requires a declared return table variable, a stored procedure is not usable as a rowset source, and a view cannot accept the customer input.

Verify this: question stem and options not transcribed.

#### Starttest second set, on-screen Q45 (same item as Starttest Q35) - PARTIAL

**Correct answers:** o.UnitPrice in the LineAmount calculation; o.SoldToCustomerKey = c.CustomerKey in the customer join.

**Rationale (shown on screen, from master):** Line amounts should use the price recorded at order time, not the current catalog price. The join must use the sold-to customer, not the ship-to customer. Adding an active-customer condition can exclude historical lines.

Verify this: the dropdown selections were not visible in the captured images. The full statement text is not transcribed. This block replaces the partial Starttest Q35 block in the master once the full text is transcribed.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| - | examtopics Q7 | UDF years since order | RETURN DATEDIFF(year, @OrderDate, GETDATE()) (D) | 100% community vote |
| - | examtopics Q25 | Days since order UDF (drag-drop) | RETURNS INT; SELECT @Days = DATEDIFF(day, @OrderDate, GETDATE()) | Full block needed |

## 5. Stored procedures and error handling

#### 94. Udemy Set 1, Q8

**Question**

You are a data engineer working with Microsoft Fabric. You are developing a stored procedure in a SQL database in Microsoft Fabric to process customer orders. The procedure must insert a new record into the Orders table and then update the Inventory table. If either operation fails, roll back all changes and record the error details in the ErrorLog table.

You write the following T-SQL code:

CREATE PROCEDURE usp_ProcessOrder

@CustomerID INT,

@ProductID INT,

@Quantity INT

AS

BEGIN

BEGIN TRY

BEGIN TRANSACTION;

INSERT INTO Orders (CustomerID, ProductID, Quantity, OrderDate)

VALUES (@CustomerID, @ProductID, @Quantity, GETDATE());

UPDATE Inventory

SET StockLevel = StockLevel - @Quantity

WHERE ProductID = @ProductID;

COMMIT TRANSACTION;

END TRY

BEGIN CATCH

-- Replace this comment with the appropriate code

END CATCH

END;

Which code block should replace the comment (--) to ensure that the transaction is rolled back and the error details are recorded in the ErrorLog table?

**Correct answer:** IF @@TRANCOUNT &gt; 0 ROLLBACK TRANSACTION;INSERT INTO ErrorLog (ErrorNumber, ErrorMessage, ErrorDate)VALUES (ERROR_NUMBER(), ERROR_MESSAGE(), GETDATE());

**Explanation (correct option):** This option first checks @@TRANCOUNT &gt; 0 to confirm an active transaction exists before issuing the rollback, which prevents a secondary error if no transaction is active. It then uses ERROR_NUMBER() and ERROR_MESSAGE() — the correct T-SQL error functions available within a CATCH block — to log accurate error details to the ErrorLog table.

**Overall explanation:** Error handling around a multi-statement transaction has a required order of operations. The catch block should first confirm that a transaction is still active before rolling back, because issuing a rollback with no open transaction raises a second error that masks the original one. The rollback should also precede any logging write, so the database is returned to a consistent state before another modification is attempted. Error details must be read using the dedicated error functions available inside a catch block, since the legacy global error variable resets after each statement and is therefore unreliable in that context. Following this sequence keeps both the data and the diagnostic record trustworthy when something fails.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect. Picked: ROLLBACK TRANSACTION;INSERT INTO ErrorLog (ErrorNumber, ErrorMessage, ErrorDate)VALUES (@@ERROR, ERROR_MESSAGE(), …

#### 100. Udemy Set 1, Q14

**Question**

You are a data engineer at a retail company working in Microsoft Fabric. You need to create a stored procedure in a SQL database in Microsoft Fabric that accepts a date parameter and returns aggregated daily sales totals for that date. The stored procedure must also handle cases where no sales data exists for the provided date by returning a result set with zero values rather than an empty result set. Which T-SQL statement correctly defines this stored procedure?

**Correct answer:** CREATE PROCEDURE usp_GetDailySales @SaleDate DATEASBEGIN SELECT ISNULL(SUM(SalesAmount), 0) AS TotalSales, ISNULL(COUNT(OrderID), 0) AS TotalOrders, @SaleDate AS SaleDate FROM dbo.SalesOrders WHERE OrderDate = @SaleDate;END;

**Explanation (correct option):** SUM over an empty set returns NULL, so wrapping it in ISNULL guarantees a numeric zero. COUNT already returns 0 for an empty set, so ISNULL around it is harmless but redundant. Because the outer SELECT is an ungrouped aggregate query, it always returns exactly one row, which means the procedure produces a single row of zeros rather than an empty result set when no sales exist for the supplied date. The CREATE PROCEDURE syntax and parameter declaration are also valid Transact-SQL.

**Overall explanation:** An ungrouped aggregate query always returns exactly one row, but SUM applied to an empty set returns NULL rather than zero, which is the behaviour the requirement has to work around. Wrapping SUM in a null-replacement function such as ISNULL guarantees a numeric value regardless of whether any rows match the supplied date. COUNT behaves differently and already returns 0 over an empty set, so wrapping it is redundant rather than wrong. The procedure itself uses standard CREATE PROCEDURE syntax with the date supplied as a parameter used in the filter. Adding a HAVING clause would filter the single aggregate row away and produce an empty result set, and the OR REPLACE form of CREATE PROCEDURE is not valid Transact-SQL syntax.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect. Picked: CREATE OR REPLACE PROCEDURE usp_GetDailySales(@SaleDate DATE)ASBEGIN SELECT COALESCE(SUM(SalesAmount), 0) AS …

#### 118. Udemy Set 2, Q7

**Question**

You are a data engineer working in Microsoft Fabric. You need to write a T-SQL stored procedure that transfers funds between two bank accounts in a SQL database in Microsoft Fabric. The procedure must ensure that if the debit from the source account succeeds but the credit to the destination account fails, the debit is rolled back. Additionally, any error details must be captured and re-raised to the calling application. Which T-SQL implementation correctly satisfies these requirements?

CREATE PROCEDURE TransferFunds

@SourceAccount INT,

@DestAccount INT,

@Amount DECIMAL(18,2)

AS

BEGIN

BEGIN TRANSACTION;

BEGIN TRY

UPDATE Accounts

SET Balance = Balance - @Amount

WHERE AccountID = @SourceAccount;

UPDATE Accounts

SET Balance = Balance + @Amount

WHERE AccountID = @DestAccount;

COMMIT TRANSACTION;

END TRY

BEGIN CATCH

ROLLBACK TRANSACTION;

DECLARE @Msg NVARCHAR(2048) = ERROR_MESSAGE();

RAISERROR(@Msg, 16, 1);

END CATCH

**Correct answer:** CREATE PROCEDURE TransferFunds

**Explanation (correct option):** This implementation wraps both UPDATE statements inside a single transaction with BEGIN TRANSACTION and COMMIT TRANSACTION, ensuring atomicity — if either update fails, the CATCH block executes ROLLBACK TRANSACTION to undo both operations. The use of THROW (without arguments) re-raises the original error with its full error number, severity, state, and message, satisfying the requirement to propagate error details to the calling application.

**Overall explanation:** A transactional procedure has three separate obligations, and a correct implementation addresses each one. Wrapping the two updates in an explicit transaction provides atomicity, so a failure after the debit cannot leave the accounts out of balance. A try and catch structure provides the control flow, with the rollback issued in the catch block so partial work is undone before anything else happens. Re-raising the error without arguments inside the catch block propagates the original error number, severity, state, and message to the caller, which the older raise mechanism cannot do because it constructs a new error. Checking a global error variable after each statement is unreliable in a multi-statement procedure because it reflects only the immediately preceding statement.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| - | examtopics Q2 | Stored procedure error handling (drag-drop) | SET @OrderId = SCOPE_IDENTITY(); IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION; THROW | Full block needed |

## 6. Triggers, change tracking and CDC

#### 143. Udemy Set 3, Q7

**Question**

A retail company needs to synchronize an Inventory table in Azure SQL Database to a search index once every fifteen minutes. The synchronization job only needs to know which primary keys were inserted, updated, or deleted since its last run so it can re-read those current rows from the base table. Historical values are not required, and the team wants the lightest possible overhead and the smallest storage footprint on the source database. Which technology should be enabled?

**Correct answer:** Change Tracking on the Inventory table.

**Explanation (correct option):** Change Tracking records only the primary keys of changed rows and the operation type, which is precisely what a job that re-reads current rows requires. Its storage footprint and overhead are correspondingly smaller than a full change feed.

**Overall explanation:** Change Tracking and Change Data Capture look similar at first glance but answer different questions, and picking the lighter one when it suffices avoids unnecessary cost. Change Tracking is a synchronous, minimal mechanism that records the primary key of each changed row and the type of operation, letting a consumer ask which rows have changed since a given version number. It deliberately does not keep old values, so its storage requirement stays small and predictable, which suits a job that will read the current row anyway. Change Data Capture retains full row images from the log and is the correct choice only when the history itself is part of the requirement. Matching the mechanism to whether historical values are actually needed is the discrimination being tested.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Change Data Capture on the Inventory table.

#### 147. Udemy Set 3, Q11

**Question**

A retail company needs to propagate row-level insert, update, and delete activity from an Orders table in Azure SQL Database to a downstream real-time pipeline. The pipeline requires the column values both before and after each change, the source applications cannot be modified, and the impact on the transactional workload must remain low. Which technology should be enabled on the database?

**Correct answer:** Change Data Capture on the Orders table, with a downstream reader that queries the generated change tables.

**Explanation (correct option):** Change Data Capture reads the transaction log asynchronously and writes both the old and new versions of each affected row into change tables. Because it works from the log rather than from triggers, it adds little overhead to the writing transactions and requires no application changes.

**Overall explanation:** Capturing a change feed with before and after images requires a mechanism that reads the transaction log rather than one that observes the current row. Change Data Capture does exactly that: a capture process scans the log asynchronously and populates per-table change tables in which updates appear as a pair of rows representing the old and new values, alongside insert and delete entries. Because capture happens after commit, writing transactions are not extended and application code remains untouched. Consumers read the change tables through the supplied enumeration functions using log sequence number boundaries, which makes incremental, resumable reads straightforward. Choosing log-based capture over trigger-based capture is the design decision this question assesses.

*Domain (Udemy):* Integrate SQL solutions with Azure services

*My attempt:* Incorrect. Picked: Temporal tables on the Orders table.

#### 164. Udemy Set 4, Q3

**Question**

You manage a dbo.Products table in Azure SQL Database and need every UPDATE to record an audit row in dbo.Products_AuditLog containing the product key, the unit price before the change, the unit price after the change, and the time of the change. The trigger must fire once per statement and must handle statements that modify many rows at once. Which implementation is correct?

**Correct answer:** An AFTER UPDATE trigger that joins the inserted and deleted pseudo-tables on the product key and inserts one audit row per affected row in a single set-based statement.

**Explanation (correct option):** Joining inserted to deleted pairs the new and old version of each modified row, which yields both prices in one pass. A single set-based INSERT correctly handles a multi-row update because the pseudo-tables contain every affected row.

**Overall explanation:** Transact-SQL triggers fire once per statement rather than once per row, and the rows affected by that statement are exposed through the inserted and deleted pseudo-tables. For an update, inserted holds the post-change version of each row and deleted holds the pre-change version, so joining them on the primary key reconstructs a before-and-after pair for every modified row. Writing the audit insert as one set-based statement over that join is both correct for multi-row updates and far cheaper than a cursor. Assigning pseudo-table contents into scalar variables is the classic defect in this pattern because it silently truncates the work to a single arbitrary row. An INSTEAD OF trigger suppresses the original operation entirely and is reserved for cases where the trigger itself performs the modification.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect. Picked: A trigger declared with a FOR EACH ROW clause that references the old and new row values.

#### 185. Udemy Set 4, Q24

**Question**

An application writes to a view in Azure SQL Database that joins two base tables. Inserts through the view currently fail because the engine cannot determine how to distribute the supplied columns across both tables. The application cannot be changed to write to the base tables directly. Which object should be created?

**Correct answer:** An INSTEAD OF INSERT trigger on the view that reads the supplied rows and inserts the appropriate columns into each base table.

**Explanation (correct option):** An INSTEAD OF trigger replaces the failing operation with logic the developer controls, so the ambiguity about which table receives which column is resolved explicitly. The application continues to issue an insert against the view unchanged.

**Overall explanation:** A view spanning more than one base table is generally not updatable, because the engine has no way to decide which underlying row each supplied column belongs to. An INSTEAD OF trigger resolves this by intercepting the data modification and substituting logic that the developer writes, so the operation against the view becomes a facade over explicit inserts into each base table. The rows the caller supplied are available through the inserted pseudo-table, which the trigger reads and distributes as required, handling key generation and ordering between the tables. Because the trigger replaces the original operation entirely, nothing is written unless the trigger writes it. This is the standard technique for making a joined view writable without changing the calling application.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect. Picked: An AFTER INSERT trigger on the view that writes the rows to both base tables.

#### Starttest Q74 (second set, on-screen Q50)

**Question**

You have an Azure SQL database named SalesDB that contains a table named dbo.SchemaChangeLog. Deployment pipelines create, alter, and drop tables in SalesDB. The pipelines must not call a logging procedure directly. You need to log the submitted T-SQL command text for table schema changes. The solution must meet the following requirements: capture table create, alter, and drop events; exclude view, index, statistics, and security changes; run automatically in SalesDB. What should you configure?

**Options**

- A. A database-scoped DDL trigger for DDL_TABLE_VIEW_EVENTS that writes values from EVENTDATA().
- B. A database-scoped DDL trigger for CREATE_TABLE and ALTER_TABLE that writes values from EVENTDATA().
- C. A database-scoped DDL trigger for DDL_DATABASE_LEVEL_EVENTS that writes values from EVENTDATA().
- D. A database-scoped DDL trigger for DDL_TABLE_EVENTS that writes values from EVENTDATA().

**Correct answer:** D

**Rationale (shown on screen):** The correct configuration uses a database-scoped DDL trigger for DDL_TABLE_EVENTS because that event group captures table create, alter, and drop events in the current database, and EVENTDATA() provides the event details and submitted T-SQL command text. The table-and-view event group is too broad because it also includes view, index, and statistics events. The database-level event group is broader still and can include security and other schema events. The explicit create-and-alter configuration is incomplete because it omits table drop events.

Screen result: D marked correct; A, B and C marked incorrect. Objective: 1.2 Implement programmability objects.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 64 | starttest Q64 | Keep embeddings synchronised with article changes | Change Event Streaming |  |
| 77 | examtopics Q29 (Topic 2) | Trigger trgMaintenanceEvents_UpdateTimestamp ON clause | ON m.VehicleId = i.VehicleId; WHERE m.LastModifiedUtc <> i.LastModifiedUtc | ON clause looks wrong; MaintenanceId would match the requirement Later screenshot: ON m.VehicleId = i.VehicleId; WHERE m.LastModifiedUtc <> i.LastModifiedUtc. Matches master row 77 |
| - | examtopics Q10 | Prevent ddl_Audit firing without dropping it | D: DISABLE TRIGGER | Check against master |
| - | examtopics Q12 | Trigger within 5 seconds, max 100 changes | CD: enable change tracking on the table and at database level | 100% community vote |
| - | examtopics Q17 | Azure Functions trigger for ToDo changes | A: enable change tracking on ToDo and dbo.ToDo | 100% community vote |

## 7. T-SQL querying: JSON, regex, window functions and CTEs

#### 103. Udemy Set 1, Q17

**Question**

You are a data engineer working in Microsoft Fabric. You have a SQL database in Microsoft Fabric that contains an Orders table with the following structure: OrderID (INT), CustomerID (INT), OrderDate (DATE), OrderDetails (NVARCHAR(MAX)) The OrderDetails column stores JSON data in the following format:{"product": "Laptop", "quantity": 2, "price": 1299.99} You need to write a query that returns one row per order, with a new JSON array column called SummaryArray that combines the CustomerID and the product value extracted from OrderDetails into a JSON array. For example, a row should produce: [101, "Laptop"]. Which T-SQL query correctly produces this result?

**Correct answer:** SELECT OrderID, JSON_ARRAY(CustomerID, JSON_VALUE(OrderDetails, '$.product')) AS SummaryArrayFROM Orders;

**Explanation (correct option):** JSON_ARRAY() constructs a JSON array from a list of scalar values, making it the right function to combine CustomerID and the extracted product string into a single JSON array like [101, "Laptop"]. JSON_VALUE() correctly extracts the scalar string value from the OrderDetails JSON column using the path expression '$.product'.

**Overall explanation:** The JSON_ARRAY function builds a JSON array literal from a list of scalar arguments and evaluates once per row, which is what a per-row array column requires. JSON_VALUE is its companion for reading a single scalar out of a stored JSON document using a path expression. Composing the two produces an array whose first element is the relational column and whose second element is the extracted property, matching the required output shape. The aggregate form of array construction is a different function that collapses many rows into one array and is only appropriate with grouping. Choosing between the per-row constructor and the aggregate constructor is the distinction this item rests on.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: SELECT OrderID, OPENJSON(OrderDetails, '$.product') AS SummaryArrayFROM OrdersWHERE CustomerID IS NOT NULL;

#### 106. Udemy Set 1, Q20

**Question**

You are a data engineer working in Microsoft Fabric. You need to write a T-SQL query against a SQL database in Microsoft Fabric to retrieve all customers from the Sales.Customers table who have placed at least one order with a total amount greater than 5000 in the Sales.Orders table. The query must use a correlated subquery to check for the existence of qualifying orders for each customer. Which T-SQL query correctly accomplishes this requirement?

**Correct answer:** SELECT c.CustomerID, c.CustomerNameFROM Sales.Customers AS cWHERE EXISTS ( SELECT 1 FROM Sales.Orders AS o WHERE o.CustomerID = c.CustomerID AND o.TotalAmount &gt; 5000);

**Explanation (correct option):** This query uses a correlated subquery with EXISTS, where the inner SELECT references c.CustomerID from the outer query, making it a true correlated subquery. For each row in Sales.Customers, the subquery is evaluated to check whether at least one order exists with TotalAmount &gt; 5000, which precisely matches the stated requirement.

**Overall explanation:** A correlated subquery is one whose inner query references a column from the outer query, which forces it to be evaluated in the context of each outer row. Pairing that pattern with an existence test is the idiomatic way to ask whether at least one related row satisfies a condition, because the engine can stop searching as soon as the first match is found. Selecting a literal inside the existence test is conventional, since the projected value is never used and only the presence of a row matters. An uncorrelated subquery would evaluate once and return a set to compare against, which answers a different question and can behave unexpectedly when nulls are present. Recognizing the reference back to the outer query is what identifies the correlated form.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: SELECT c.CustomerID, c.CustomerNameFROM Sales.Customers AS cWHERE c.CustomerID IN ( SELECT CustomerID FROM Sales.Orders …

#### 124. Udemy Set 2, Q13

**Question**

You are a data engineer working with Microsoft Fabric. You have a SQL database that contains an Orders table with the following columns:

OrderID    INT

CustomerID INT

OrderDate  DATE

Items      NVARCHAR(MAX)

The Items column stores order items as a JSON array, for example:

[

{"ProductID":101,"Qty":2},

{"ProductID":205,"Qty":1}

]

You need to return one row for each item in every order, with OrderID, ProductID, and Qty exposed as separate columns.

Which T-SQL query correctly uses OPENJSON to return the required result?

SELECT

o.OrderID,

JSON_VALUE(o.Items, '$.ProductID') AS ProductID,

JSON_VALUE(o.Items, '$.Qty') AS Qty

**Correct answer:** SELECT

**Explanation (correct option):** OPENJSON with a WITH clause parses each element of the JSON array stored in Items and maps the ProductID and Qty properties to typed columns. The CROSS APPLY causes one output row to be generated per array element, correctly flattening the array into individual rows for every order item.

**Overall explanation:** Shredding a JSON array stored in a column into relational rows is done with the JSON table-valued function together with a schema definition. The with clause names each output column, gives it a type, and supplies the path to the property inside each array element, which produces typed columns rather than untyped text. Applying the function per row of the outer table requires a lateral join, so that each order contributes one output row for every element in its array. Without that lateral application the function has no row context and cannot reference the column holding the document. The result is a flat, typed rowset that behaves like any other table for filtering, aggregation, and joining.

*Domain (Udemy):* Implement programmability objects

*My attempt:* Incorrect.

#### 127. Udemy Set 2, Q16

**Question**

You are designing an Azure SQL Database to store customer order data. The Orders table contains a JSON column named order_details, which includes a status field. Analysts frequently query orders by the status value stored in the JSON, for example:

SELECT order_id, order_details

FROM dbo.Orders

WHERE JSON_VALUE(order_details, '$.status') = 'Shipped';

The table contains millions of rows, and these queries are performing poorly. You need to improve query performance for this filtering pattern while making the fewest possible changes to the existing schema.

What should you do?

**Correct answer:** Add a computed column that extracts the status value using JSON_VALUE, and create a nonclustered index on that computed column.

**Explanation (correct option):** Adding a computed column that uses JSON_VALUE(order_details, '$.status') and then creating a nonclustered index on that computed column allows the query optimizer to use the index when filtering on the extracted JSON value. This approach improves query performance with minimal schema redesign, as the existing JSON column and application code remain unchanged.

**Overall explanation:** Filtering on a value that lives inside a JSON document normally forces a scan, because the engine has no statistics or index structure for a property it must extract at runtime. A computed column that extracts the property with a scalar JSON function gives that value a name and a type, and persisting or indexing it lets the optimizer treat it like any other column. A nonclustered index on the computed column then supports a seek for equality predicates on the extracted value, which is what removes the scan. The stored JSON stays as it is, so no application change or schema redesign is needed and existing queries continue to work. This makes it the lowest-disruption option for a filtering pattern over semi-structured data.

*Domain (Udemy):* Optimize database performance

*My attempt:* Incorrect. Picked: Create a full-text index on the order_details column to enable faster text-based searching within the JSON string.

#### 136. Udemy Set 2, Q25

**Question**

A data engineer at a retail company is building a customer deduplication pipeline in Microsoft Fabric using a Warehouse. The source table dbo.customers contains customer names that were entered manually and may include typos or slight variations. The engineer needs to identify pairs of customer records where the names are very similar but not identical, using a threshold that returns only highly similar matches. Specifically, they want to use a function that returns a value between 0 and 100, where 100 represents an exact match, and they want to return only pairs with a similarity score of 85 or above. Which T-SQL query correctly accomplishes this goal?

**Correct answer:** SELECT a.customer_id, b.customer_id, EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) AS similarity_scoreFROM dbo.customers aJOIN dbo.customers b ON a.customer_id &lt; b.customer_idWHERE EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) &gt;= 85;

**Explanation (correct option):** EDIT_DISTANCE_SIMILARITY returns an integer between 0 and 100, where 100 indicates an exact match and higher values represent greater similarity. Using &gt;= 85 correctly filters for highly similar name pairs, and a.customer_id &lt; b.customer_id ensures each pair is returned only once without self-joins.

**Overall explanation:** Fuzzy matching functions differ in the scale they return, and the requirement dictates which one fits. A normalized similarity function returns a value between zero and one hundred where one hundred means the strings are identical, which maps directly onto a business threshold expressed as a percentage. A raw edit distance instead returns a count of character operations, so the same numeric threshold means different things for short and long names and cannot be applied uniformly. Another common function returns a fractional value between zero and one, which would require the threshold to be rescaled. Filtering on a similarity score at or above the stated cutoff isolates the near-duplicate pairs that a deduplication process should review.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: SELECT a.customer_id, b.customer_id, EDIT_DISTANCE_SIMILARITY(a.customer_name, b.customer_name) AS similarity_scoreFROM …

#### 173. Udemy Set 4, Q12

**Question**

A table named customer_data has a phone_number column holding values in mixed formats such as parenthesized area codes, hyphenated groups, digits only, and values prefixed with a country code. You need to return only the rows whose value matches a ten digit North American pattern, permitting an optional leading country code, optional parentheses around the area code, and hyphens or spaces as separators. Which approach should you use?

**Correct answer:** Filter with REGEXP_LIKE, passing the column and a pattern anchored at both ends that makes the country code and the separators optional.

**Explanation (correct option):** REGEXP_LIKE evaluates a pattern as a boolean predicate, which is exactly what a WHERE clause needs. Anchoring the pattern at the start and end prevents partial matches inside longer strings.

**Overall explanation:** Validating a format is a predicate problem, so the function chosen must return a truth value rather than a transformed string. REGEXP_LIKE takes the input expression and a pattern and can be placed directly in a WHERE clause, which keeps the filter declarative and set-based. Anchoring the pattern matters because an unanchored expression matches anywhere in the value, which would accept a valid number embedded in surrounding junk. Optional elements are expressed with a question mark quantifier and character classes cover the acceptable separators, which allows one expression to admit all four documented formats. The classic wildcard operators cannot express optionality or repetition and are therefore unsuitable for format validation of this kind.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: Filter with PATINDEX using the same regular expression.

#### 183. Udemy Set 4, Q22

**Question**

A table named customer_contacts contains a phone_number column in inconsistent formats. The rows have already been validated, and you now need to produce a normalized output column named clean_phone that contains only the ten digits, together with a separate column holding just the three digit area code extracted from each value. Which combination of functions should you use?

**Correct answer:** Use REGEXP_REPLACE with a negated digit character class to remove every non-numeric character, and REGEXP_SUBSTR to return the first three digit group.

**Explanation (correct option):** Replacing everything that is not a digit collapses any of the input formats to the bare digits needed for clean_phone. REGEXP_SUBSTR returns the matched text itself, which is what extracting the area code requires.

**Overall explanation:** Normalization and extraction are transformation problems, so they call for the regular expression functions that return strings rather than the one that returns a predicate. A replacement driven by a negated digit class is format-agnostic: it removes parentheses, spaces, dots, and hyphens without needing to know in advance which ones appear, leaving only the digits. Extraction is different again, because the requirement is the matched text itself rather than a cleaned copy of the whole value, and the substring function returns exactly that occurrence. Choosing among the predicate, replacement, and extraction members of this function family based on the shape of the required output is the skill being assessed. Applying these transformations in a set-based projection also keeps the work in the engine rather than in client code.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: Use REGEXP_LIKE to strip the separators and REGEXP_COUNT to return the area code.

#### 184. Udemy Set 4, Q23

**Question**

Using a SQL database in Microsoft Fabric, you must first aggregate a sales table into one row per region and month, then add a column showing the rank of each month within its region by total sales, with tied months receiving the same rank and no gaps in the numbering. Which approach produces this result?

**Correct answer:** Aggregate in a common table expression, then apply DENSE_RANK partitioned by region and ordered by the monthly total in descending order.

**Explanation (correct option):** Aggregating first is necessary because the ranking must operate on monthly totals rather than individual sales rows. DENSE_RANK assigns equal values to ties and continues numbering without skipping, which matches the stated requirement exactly.

**Overall explanation:** Two distinct decisions are combined here. The first is sequencing: a ranking over aggregated values requires that the aggregation happen in an earlier logical step, which a common table expression provides cleanly by producing one row per region and month for the outer query to rank. The second is the choice of ranking function, since the three available functions treat ties differently. ROW_NUMBER never produces a tie and assigns arbitrary ordering among equal values, RANK repeats a value for ties and then skips ahead by the number of tied rows, and DENSE_RANK repeats the value and continues with the next consecutive number. A requirement for equal ranks with no gaps therefore points to only one of them, and reading the tie-handling clause carefully is what separates these functions.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Incorrect. Picked: Aggregate in a common table expression, then apply NTILE with four buckets partitioned by region.

#### 186. Udemy Set 4, Q25

**Question**

You are querying a sales table with RegionID, SaleDate, and Revenue columns through a SQL database in Microsoft Fabric. You need each row to carry a running total of revenue for its region, accumulated in date order and restarting for each region. Which construct produces this result?

SUM(Revenue) OVER (

PARTITION BY RegionID

ORDER BY SaleDate

ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW

**Correct answer:** SUM(Revenue) OVER (

**Explanation (correct option):** Partitioning restarts the accumulation for each region and ordering by date defines the sequence in which rows accumulate. The explicit frame from the start of the partition to the current row is what makes the aggregate cumulative rather than a partition total.

**Overall explanation:** A window function keeps every detail row while computing an aggregate over a defined set of neighbouring rows. The partition clause divides the result into independent groups so the calculation restarts at each region boundary, and the order clause fixes the sequence within a partition. The frame clause then states which rows contribute to each calculation, and a frame beginning at the start of the partition and ending at the current row is the definition of a running total. Omitting the frame while supplying an order clause defaults to a range-based frame that groups rows sharing the same ordering value, which produces subtly different results when several sales occur on one date. Stating the frame explicitly makes the intent unambiguous and is the recommended practice.

*Domain (Udemy):* Write advanced T-SQL code

*My attempt:* Correct.

#### Starttest Q19 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Employee. The table stores an organizational hierarchy and includes the following columns: EmployeeID, which identifies the employee; ManagerID, which identifies the employee's manager and is NULL for top-level employees; DisplayName, which stores the employee name. You need to return all employees in the hierarchy, including top-level employees. The result must include a Depth value that starts at 0 for top-level employees and increases by 1 for each lower level. Which query pattern should you use?

**Options**

- A. A nonrecursive CTE that starts with ManagerID IS NULL and joins only the first level of direct reports.
- B. A recursive CTE that starts with ManagerID IS NOT NULL and matches each employee's ManagerID to the prior level's EmployeeID.
- C. A recursive CTE that starts with ManagerID IS NULL and matches the prior level's ManagerID to each employee's EmployeeID.
- D. A recursive CTE that starts with ManagerID IS NULL and matches each employee's ManagerID to the prior level's EmployeeID.

**Correct answer:** D

**Rationale (shown on screen):** The correct pattern uses a recursive CTE that starts with top-level employees and recursively joins each employee's ManagerID to the prior level's EmployeeID, which expands the hierarchy from managers to all lower-level employees while incrementing depth. Starting with non-top-level employees excludes the root rows, reversing the join direction walks the hierarchy incorrectly, and a nonrecursive one-level join cannot return all lower levels.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q21 (starttest.com, ITD version)

**Question**

You have a SQL Server database that contains a table named dbo.Customers. The table stores customer profiles and includes a Preferences column of the json type. Preferences contains the following JSON properties: interests, an array of interest values; loyaltyTier, a scalar loyalty tier value. The order of values in interests varies by customer. You need to return customers whose interests array contains premium, regardless of the value's position in the array. Which predicate approach should you use?

**Options**

- A. Extract the interests array by using JSON_QUERY and compare it to a scalar value.
- B. Search the loyaltyTier property by using JSON_CONTAINS.
- C. Search the interests array by using JSON_CONTAINS with an array wildcard path.
- D. Compare the first element of the interests array by using JSON_VALUE.

**Correct answer:** C

**Rationale (shown on screen):** The correct approach uses JSON_CONTAINS against the interests array with an array wildcard path because the required value can appear in any array position. Comparing only the first array element would miss matches later in the array, extracting the array with JSON_QUERY does not test whether a scalar value exists in the array, and searching loyaltyTier checks the wrong JSON property.

Screen result: A, B and D marked incorrect; C marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q27 (starttest.com, ITD version)

**Question**

You have a SQL Server database that contains a table named dbo.LeadIntake. The table stores leads from web forms and includes the following columns: LeadID, which identifies the lead; PhoneText, which stores a U.S. phone number as entered by a user. PhoneText can include spaces, punctuation, and parentheses. You need to create a query that validates and normalizes the phone numbers. The solution must meet the following requirements: ignore formatting characters during validation; mark a row as valid only when the normalized value has exactly 10 digits; return the normalized phone number as digits only. How should you complete the SELECT statement? Each correct selection is worth one point.

**Answer area (completed statement)**

WITH NormalizedPhones AS (SELECT LeadID, REGEXP_REPLACE(PhoneText, '\D', '') AS PhoneDigits FROM dbo.LeadIntake) SELECT LeadID, CASE WHEN REGEXP_LIKE(PhoneDigits, '^\d{10}$') THEN N'Valid' ELSE N'Invalid' END AS PhoneStatus, PhoneDigits FROM NormalizedPhones;

- First selection (REGEXP_REPLACE pattern): '\D' (options shown: '[0-9]'; '\D'; '\d'; '\s')
- Second selection (REGEXP_LIKE pattern): '^\d{10}$' (options shown: '\d{10}'; '^\D{10}$'; '^\d{10}$'; '^\d{7,10}$')

**Rationale (shown on screen):** The correct completion removes non-digit characters from PhoneText and then validates that the normalized value contains exactly 10 digits from start to end. Removing digits would leave only formatting characters, removing numeric ranges would also remove the required output, and removing only spaces would leave punctuation. A pattern without anchors could match a 10-digit substring inside a longer value, a non-digit pattern validates the wrong character type, and a 7-to-10 digit range does not enforce the required 10-digit phone number.

Verify this: the screens show the dropdown options, but the selected values were hidden behind the open list, so both answers are taken from the rationale. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q28 (starttest.com, ITD version)

**Question**

You have a SQL database that contains a table named dbo.SensorReadings. The table includes DeviceId, which identifies the device; ReadingId, which identifies the reading; ReadingTime, which stores when the reading occurred; and Temperature, which stores the measured temperature. For each device, ReadingTime and ReadingId define the reading order. You need to return each reading with the previous and next temperature for the same device. The solution must meet the following requirements: compare readings only within the same device; use chronological order by reading time and reading ID; use the current temperature when an adjacent reading does not exist. How should you complete the query? Each correct selection is worth one point.

**Answer area (completed statement)**

SELECT DeviceId, ReadingId, ReadingTime, Temperature, LAG(Temperature, 1, Temperature) OVER SensorWindow AS PreviousTemperature, LEAD(Temperature, 1, Temperature) OVER SensorWindow AS NextTemperature FROM dbo.SensorReadings WINDOW SensorWindow AS (PARTITION BY DeviceId ORDER BY ReadingTime, ReadingId);

- PARTITION BY: DeviceId (options shown: DeviceId; ReadingId; ReadingTime; Temperature)
- ORDER BY: ReadingTime, ReadingId (options shown: DeviceId, ReadingId; ReadingId; ReadingTime DESC, ReadingId DESC; ReadingTime, ReadingId)

**Rationale (shown on screen):** The correct completion partitions by DeviceId so previous and next values are compared only within the same device, and orders by ReadingTime, ReadingId to apply the required chronological reading order. Partitioning by reading, time, or temperature would group rows incorrectly, and the other order choices do not match the required sequence.

Verify this: the screens show the dropdown options, but the final selected values were not visible in the captured images, so both answers are taken from the rationale. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q30 (starttest.com, ITD version)

**Question**

You have a query that returns one row per order. The result includes: CustomerID, which identifies the customer; SalesOrderID, which identifies the order; OrderDate, which stores the order date; and TotalDue, which stores the order total. You need to calculate a three-row trailing moving average of TotalDue separately for each customer. Rows must be ordered by OrderDate and then SalesOrderID. Which window definition should you use?

**Options**

- A. Partition by CustomerID, order by OrderDate and SalesOrderID, and use a row frame from two preceding rows through the current row.
- B. Partition by CustomerID, order by OrderDate and SalesOrderID, and use a row frame from the current row through two following rows.
- C. Partition by CustomerID without defining an order or row frame.
- D. Use one partition for all rows, order by OrderDate and SalesOrderID, and use a row frame from two preceding rows through the current row.

**Correct answer:** A

**Rationale (shown on screen):** The correct window definition partitions rows by CustomerID, orders each customer's rows by OrderDate and SalesOrderID, and uses a frame from two preceding rows through the current row to calculate a three-row trailing moving average. Using one partition would average across customers, using following rows would calculate a forward-looking average, and omitting the order and row frame would not define the required moving window.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q31 (starttest.com, ITD version)

**Question**

You have an Azure SQL database that contains a table named dbo.Products. The table stores product records and includes: ProductID, which identifies the product; CategoryID, an indexed category identifier; IsActive, an indexed active-status flag; and Name, the product name. A product search feature accepts a category ID and a search term. Product names can contain typos and word variants. You need to return active products in the selected category whose names are at least 70 percent similar to the search term. The solution must reduce the number of rows evaluated by the fuzzy matching function. Which approach should you use?

**Options**

- A. Apply the indexed category and active filters first, then keep rows with an EDIT_DISTANCE_SIMILARITY score of at least 70.
- B. Apply EDIT_DISTANCE_SIMILARITY to all product rows first, then keep rows with a score of at least 70.
- C. Apply the indexed category and active filters first, then keep rows with an EDIT_DISTANCE value of at least 70.
- D. Apply the indexed category and active filters first, then keep rows with a JARO_WINKLER_DISTANCE value of at least 0.70.

**Correct answer:** A

**Rationale (shown on screen):** The correct approach first narrows the candidate rows by using the indexed category and active-status filters, then applies EDIT_DISTANCE_SIMILARITY because that function returns a 0-to-100 similarity score and a value of 70 represents at least 70 percent similarity. EDIT_DISTANCE and JARO_WINKLER_DISTANCE return distance values rather than percentage similarity scores, so the stated thresholds do not express the requirement. Applying fuzzy matching to all rows would ignore the requirement to reduce the number of rows evaluated by the fuzzy function.

Screen result: B, C and D marked incorrect; A marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q32 (starttest.com, ITD version)

**Question**

You have a query that needs two common table expressions (CTEs): ProductSales, which summarizes sales by product; and HighValueProducts, which filters the summarized rows from ProductSales. You need HighValueProducts to reference ProductSales in the same statement. Which CTE definition pattern should you use?

**Options**

- A. Use two WITH clauses, define one CTE in each clause, and define ProductSales before HighValueProducts.
- B. Use one WITH clause, separate the CTE definitions with a comma, and define HighValueProducts before ProductSales.
- C. Use one WITH clause, omit the comma between CTE definitions, and define ProductSales before HighValueProducts.
- D. Use one WITH clause, separate the CTE definitions with a comma, and define ProductSales before HighValueProducts.

**Correct answer:** D

**Rationale (shown on screen):** The correct pattern uses a single WITH clause, separates multiple CTE definitions with commas, and defines ProductSales before HighValueProducts so the second CTE can reference the first. A second WITH clause is not valid for defining multiple CTEs in one statement, a forward reference to a later CTE is not allowed, and omitting the comma between CTE definitions is invalid syntax.

Screen result: A, B and C marked incorrect; D marked correct. Objective: 1.3 Write advanced T-SQL code.

#### Starttest Q62 (second set, on-screen Q19)

**Question**

You have a T-SQL query that returns one row of relational data for an LLM grounding prompt. The query already uses FOR JSON PATH and must preserve null properties. The downstream parser expects properties at the top level of the returned JSON value. You need to add one FOR JSON option. Which option should you add?

**Options**

- A. WITHOUT_ARRAY_WRAPPER
- B. ROOT('context')
- C. INCLUDE_NULL_VALUES
- D. FOR JSON AUTO

**Correct answer:** A

**Rationale (shown on screen):** The correct answer is to specify WITHOUT_ARRAY_WRAPPER because the query returns a single row and the application needs one JSON object, not the default JSON array that FOR JSON produces. ROOT('context') only adds a top-level wrapper element and still leaves the array in place, INCLUDE_NULL_VALUES only changes whether null properties appear in the output, and FOR JSON AUTO changes how columns are shaped into JSON based on the SELECT structure but does not remove the array wrapper.

Screen result: A marked correct; B, C and D marked incorrect. Objective: 3.3 Design and implement RAG.

Verify this: the stem says the query "must preserve null properties", and the screen key is A (WITHOUT_ARRAY_WRAPPER). The rationale says INCLUDE_NULL_VALUES is the option that keeps nulls. Only one option may be chosen, so the key follows the screen. Check against the source before relying on it.

#### Starttest Q69 (second set, on-screen Q38) - PARTIAL

**Question (summary only):** Extract closed-order item rows

**Correct answer:** C (extract orderStatus and customer.id with JSON_VALUE; expand items with CROSS APPLY OPENJSON).

**Rationale (from study guide):** JSON_VALUE on the array gives no row expansion (A); OPENJSON on the root with scalar item paths gives no per-item rows (B); JSON_QUERY returns an object or array, not the scalar status (D).

Verify this: question stem and options not transcribed.

#### Starttest Q71 (second set, on-screen Q40) - PARTIAL

**Question (summary only):** Extract a product code with REGEXP_SUBSTR

**Correct answer:** C: REGEXP_SUBSTR with case-insensitive matching, returning capture group 1.

**Rationale (from study guide):** Case-insensitive matching covers lowercase `sku`; capture group 1 returns only the code after the prefix. REGEXP_INSTR returns a position, case-sensitive matching misses lowercase prefixes, and the full match includes the prefix.

Verify this: question stem and options not transcribed.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 84 | certlibrary Q13 | Extract the first phone number, digits only, and a validity status | REGEXP_SUBSTR; REGEXP_REPLACE with \D; REGEXP_LIKE = 1 | Different from starttest Q27 |
| - | examtopics Q1 | Contoso case: FeedbackJson similarity query (CONTAINS, EDIT_DISTANCE_SIMILARITY, ORDER BY SimilarityScore DESC) | Solution panel captured; placements: JSON_VALUE(f.FeedbackJson, '$.text') AS FeedbackText; EDIT_DISTANCE_SIMILARITY(...) AS SimilarityScore | Case study; full transcription needed |
| - | examtopics Q5 | Normalise email by removing subaddressing | C: REGEXP_REPLACE(JSON_VALUE(Payload, '$.customer_email'), '\+.*@', '@') | 80% community vote |
| - | examtopics Q6 | Days-range filter on CreateDate (SARGable) | SET @EndDate = DATEADD(day, 1, @StartDate); WHERE o.CreateDate >= @StartDate AND o.CreateDate < @EndDate | Drag-drop |
| - | examtopics Q9 | REGEXP_SUBSTR on nvarchar(max) | B: cast MessageText to nvarchar(4000) first | 100% community vote; check against master Q9 |
| - | examtopics Q13 | RawNumber / DigitsOnly / PhoneStatus query (drag-drop) | REGEXP_SUBSTR; REGEXP_REPLACE(REGEXP_SUBSTR(...)); REGEXP_LIKE(...) = 1 | Different from master Starttest Q27. Looks like the same item as row 84 (certlibrary Q13) |
| - | examtopics Q16 | Fabrikam case: GetActiveProcedures | WHERE p.PatientId IN ...; WHERE p.PatientId = pr.PatientId | Case study; needs full transcription |
| - | examtopics Q18 | PhoneNUmerals CTE (drag-drop) | JSON_VALUE(c.ProfileJson, '$.contact.phone') AS PhoneRaw; REGEXP_REPLACE(p.PhoneRaw, '[^0-9]', '') AS PhoneNUmerals; WHERE p.PhoneRaw IS NOT NULL | Full block needed |
| - | examtopics Q21 | Earliest ticket per customer per day (HOTSPOT) | JSON_VALUE for the partition key; ROW_NUMBER() OVER; rn = 1 | Community vote 100% A |

## 8. Copilot and AI-assisted development tools

#### 89. Udemy Set 1, Q3

**Question**

A data engineer at Contoso is working in Microsoft Fabric and wants to use Copilot to assist with writing T-SQL queries inside a SQL database item. The engineer opens the SQL query editor but finds that the Copilot pane is not available. The workspace is assigned to a paid F4 capacity in a supported region. Which action must be completed first to make Copilot available in the Microsoft Fabric SQL query editor?

**Correct answer:** Ensure that a Fabric administrator has enabled the "Users can use Copilot and other features powered by Azure OpenAI" tenant setting in the Fabric Admin portal.

**Explanation (correct option):** Microsoft Learn documents that enabling Copilot in Fabric is done in the Fabric admin portal by turning on the tenant setting "Users can use Copilot and other features powered by Azure OpenAI" (optionally scoped to security groups, and optionally delegated to capacity administrators). Until that setting permits the user, Copilot does not surface in the SQL query editor.

**Overall explanation:** Copilot features in Microsoft Fabric are gated at the tenant level before any user-facing surface exposes them. An administrator enables "Users can use Copilot and other features powered by Azure OpenAI" in the Fabric admin portal, and until that happens the assistant does not appear in the SQL query editor regardless of a user's own permissions or workspace role. The workspace must also sit on a paid capacity of F2 or higher (P1 or higher), because Copilot consumption is billed against capacity units and trial SKUs are not supported. If the capacity's region sits outside the US or the EU data boundary, the separate cross-geo processing tenant setting must also be enabled. Note that the assistant embedded in the Fabric SQL query editor is Microsoft Copilot in Fabric, not GitHub Copilot; GitHub Copilot is a separate product used in IDEs such as Visual Studio Code. Troubleshooting a missing Copilot entry point therefore starts with tenant settings and capacity, not with licences for a different product.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools

*My attempt:* Correct.

#### 114. Udemy Set 2, Q3

**Question**

A data engineer at a financial services company is using Microsoft Fabric's Copilot feature to generate T-SQL queries against a SQL database in Microsoft Fabric. The database contains tables with sensitive customer financial data, including personally identifiable information (PII). A security review is required before the team can proceed. Which security concern should the engineer prioritize reporting to the security team regarding the use of Copilot in this context?

**Correct answer:** The natural language prompts and schema metadata submitted to Copilot may be sent to Microsoft's AI backend services, meaning sensitive table names, column names, and query context could leave the organizational boundary.

**Explanation (correct option):** When a user submits natural language prompts to Copilot in Microsoft Fabric, schema metadata such as table names, column names, and contextual information about the data model may be transmitted to Microsoft's AI backend to generate SQL. In environments with sensitive or regulated data such as PII in financial services, this data egress represents a genuine and documented security concern that must be reviewed against data residency, compliance, and privacy policies.

**Overall explanation:** The security consideration specific to assistant features is what leaves the trust boundary, not what the assistant is permitted to read. Natural language prompts and the schema metadata supplied as context are transmitted to the service that generates the response, so table names, column names, and query fragments describing sensitive data travel outside the workspace. The assistant continues to honour existing permissions, so it cannot return rows a user could not query directly, but metadata exposure is a separate concern from row access. Organizations working with regulated data should therefore review the service's data handling commitments and the tenant-level settings that govern where and whether these features are enabled. Framing the review around the metadata boundary is what makes the security discussion accurate.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools

*My attempt:* Incorrect. Picked: Copilot caches all generated SQL queries in a publicly accessible Azure Blob Storage container by default, making query …

#### 131. Udemy Set 2, Q20

**Question**

You are a data engineer at a retail company using Microsoft Fabric. Your team is developing T-SQL queries against a SQL database in Microsoft Fabric using GitHub Copilot in Visual Studio Code. You want GitHub Copilot to consistently generate SQL code that follows your organization's standards, such as always using explicit column names instead of SELECT *, adding error handling with TRY...CATCH blocks, and following a specific naming convention for aliases. You want these standards applied automatically across all developers working in the repository without requiring each person to re-enter instructions in every Copilot chat session. Which approach should you use to implement these persistent, repository-level coding standards for GitHub Copilot?

**Correct answer:** Create a .github/copilot-instructions.md file in the repository root that documents your SQL coding standards, which GitHub Copilot will automatically use as context when generating code suggestions for all developers working in that repository.

**Explanation (correct option):** The .github/copilot-instructions.md file is the designated GitHub Copilot instruction file that provides persistent, repository-level context to GitHub Copilot. When this file exists in the repository, Copilot automatically incorporates its contents as background instructions for all developers working in that repository, ensuring consistent code generation without manual re-entry of standards.

**Overall explanation:** Coding standards applied to an assistant are most reliable when they live with the code rather than in each developer's habits. A repository instruction file is read automatically when the assistant is used within that repository, so the standards apply to everyone who clones it without any individual configuration. Because the file is version controlled, changes to the standards are proposed, reviewed, and merged in exactly the same way as changes to the schema itself. Instructions written as concrete and checkable rules produce far more consistent results than general aspirations, so requirements such as explicit column lists and a specific error handling pattern should be stated directly. Generated code still needs review, since the instructions guide the assistant rather than constrain it absolutely.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools

*My attempt:* Correct.

#### 172. Udemy Set 4, Q11

**Question**

A developer wants GitHub Copilot to generate Transact-SQL that references the real tables, columns, and relationships of a SQL Server database, without pasting schema details into each chat prompt. Which action gives the assistant that awareness?

**Correct answer:** Connect the Copilot chat session to the SQL Server Model Context Protocol server endpoint so the assistant can retrieve schema metadata on demand.

**Explanation (correct option):** The protocol gives the assistant a defined channel through which it can request metadata about the connected database. Because the schema is fetched when it is needed, suggestions reflect the current objects rather than a copy that drifts out of date.

**Overall explanation:** The quality of generated Transact-SQL depends almost entirely on whether the assistant knows what the database actually contains. The Model Context Protocol standardizes how an assistant discovers and calls external context sources, and connecting a chat session to a database server endpoint lets it enumerate tables, columns, data types, and relationships while forming a response. Because that retrieval happens per request, the context stays current as the schema evolves and needs no manual maintenance. The result is code that references real objects rather than plausible-sounding invented ones, which is the difference between output that runs and output that fails on execution. Reviewing generated statements before running them remains necessary regardless of how good the supplied context is.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools

*My attempt:* Incorrect. Picked: Paste a sample of rows from the largest tables at the start of each session.

#### 178. Udemy Set 4, Q17

**Question**

A team develops a SQL Database Project in Visual Studio Code and wants GitHub Copilot to help write migration scripts that follow the team's conventions, such as explicit column lists instead of wildcard projections, error handling around modifications, and a fixed alias naming style. The conventions must apply automatically for every developer who clones the repository, without anyone restating them in each chat session. Which approach should the team use?

**Correct answer:** Commit a custom instructions file to the repository so the conventions are supplied to Copilot automatically for everyone working in that repository.

**Explanation (correct option):** Instructions committed to the repository travel with the code, so every clone picks them up without individual configuration. Because they are version controlled, changes to the conventions are reviewed like any other change.

**Overall explanation:** Schema awareness and behavioural convention are separate concerns, and this one is about consistency of style across a team rather than knowledge of objects. A custom instructions file placed in the repository is read automatically when the assistant is used within that workspace, so its guidance applies to every contributor without individual setup. Keeping it in source control means the conventions are reviewed, versioned, and evolved through the same pull request process as the schema itself. Instructions should be written as concrete, checkable rules such as requiring explicit column lists or a specific error handling pattern, since vague guidance produces inconsistent results. Generated code still requires review, because the instruction file guides the assistant rather than constraining it.

*Domain (Udemy):* Design SQL solutions with AI-assisted tools

*My attempt:* Incorrect. Picked: Add the conventions as comments at the top of each SQL file in the project.

#### Starttest Q15 (starttest.com, ITD version)

**Question**

You have an MCP server named Server1 that runs in Azure Container Apps and connects to an Azure SQL database for an AI assistant. The container app has a system-assigned managed identity. The database contains the following tables: dbo.Cases and dbo.Comments (support case data); dbo.Connections (integration endpoint metadata); dbo.Secrets (agent tool credentials). You need to complete the MCP server configuration. The solution must meet the following requirements: avoid storing database credentials in the configuration; prevent tool calls from changing database state; block access to tables that store secrets or sensitive configuration. How should you configure Server1? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (options and answers)**

- Authentication type: azure-identity (options shown: anonymous; api-key; azure-identity; sql-password)
- deniedTables: ["dbo.Connections", "dbo.Secrets"] (options shown: ["dbo.Cases", "dbo.Comments"]; ["dbo.Comments", "dbo.Connections"]; ["dbo.Connections", "dbo.Secrets"]; ["sys.objects", "INFORMATION_SCHEMA.TABLES"])
- Already set in the answer area: "allowedOperations": ["read"]; "maxRowsReturned": 1000; transport "stdio"; scope "https://database.windows.net/.def..."

**Rationale (shown on screen):** The completion uses azure-identity because the MCP server has a system-assigned managed identity and should authenticate to Azure SQL without stored credentials. It denies access to dbo.Connections and dbo.Secrets because those tables contain sensitive configuration and credentials, while the read-only operation setting prevents tool calls from changing database state. Password, API key and anonymous authentication do not meet the managed identity requirement, and denying case data, a mixed set of tables, or metadata views does not correctly block the sensitive application tables.

Verify this: the screens show the dropdown options, but the selected values for the authentication type and deniedTables were not visible after selection, so both answers are taken from the rationale. Objective: 2.1 Implement data security and compliance.

#### Starttest Q20 (starttest.com, ITD version)

**Question**

You have an Azure SQL database named Database1 that contains customer PII. A developer uses GitHub Copilot in Visual Studio Code with the MSSQL extension. The developer has: an active connection to Database1; a T-SQL script open in the active editor tab; an exported query-output CSV open in another editor tab; migration scripts in the workspace that are not open; credentials referenced through environment variables. You need to identify which database-related content is technically in scope to be sent to GitHub Copilot for processing. The solution must account for content that may contain PII or regulated database metadata before policy review. Which three content types should you identify? Each correct answer presents part of the solution. Each correct selection is worth one point.

**Options**

- A. The active T-SQL script
- B. Table and column metadata from Database1
- C. Credentials stored in environment variables
- D. Migration scripts that are not open
- E. The open query-output CSV
- F. Current row data from tables referenced by the script

**Correct answers:** A, B, E

**Rationale (shown on screen):** The database-related content technically in scope includes the active T-SQL script, the open CSV file, and table and column metadata from the active database connection, because Copilot can use active editor content, open-file context, and connected database schema context. Current row data from referenced tables is not automatically identified as transmitted merely because a script references those tables. Environment-variable credentials should remain outside prompts and visible files, and migration scripts that are not open are not part of the open editor context described in the scenario.

Screen result: A, B and E marked correct; C, D and F marked incorrect. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q29 (starttest.com, ITD version)

**Question**

You have a GitHub repository that contains T-SQL scripts for an Azure SQL database. Developers have GitHub Copilot access. Their managed devices allow browser-based development tools but block local IDE installations. You need to enable a repository-based T-SQL development workflow. The solution must meet the following requirements: use GitHub Codespaces; provide Copilot Chat while developers edit the T-SQL scripts; avoid installing a local IDE. Which two actions should you perform? Each correct answer presents part of the solution.

**Options**

- A. Verify that GitHub Copilot and GitHub Copilot Chat are available in the codespace.
- B. Add the GitHub Copilot for Azure extension to the codespace.
- C. Create a codespace from the GitHub repository.
- D. Configure SSMS 22 with the AI Assistance workload on each device.
- E. Enable Copilot and Azure OpenAI features for Microsoft Fabric.

**Correct answers:** A and C

**Rationale (shown on screen):** The correct actions are to create a codespace from the GitHub repository and ensure GitHub Copilot and GitHub Copilot Chat are available in that codespace, because Codespaces provides a browser-based development environment for repository content. Configuring SSMS 22 requires a local IDE installation, which the managed devices do not allow. Fabric Copilot settings apply to Microsoft Fabric experiences, not GitHub Codespaces, and GitHub Copilot for Azure is not required for editing repository-based T-SQL scripts with Copilot Chat. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q33 (starttest.com, ITD version)

**Question**

You have a GitHub repository used for feature-branch T-SQL development. Developers use GitHub Copilot Chat in Visual Studio Code Agent mode. The workspace contains a .vscode/mcp.json file that is committed to the repository. Two SQL MCP endpoints are available: Endpoint1, a development Azure SQL database that contains masked sample data; and Endpoint2, a production Azure SQL database that contains customer data in a compliance boundary. Developers use Copilot only to understand object names, columns, and relationships. You need to configure the MCP connection for routine development. The solution must meet the following requirements: use the nonproduction database context; keep the connection attributable to the signed-in developer; avoid storing reusable secrets in the repository; grant only object-discovery capability. How should you configure the MCP connection? Select the appropriate options in the answer area. Each correct selection is worth one point.

**Answer area (options shown)**

- Endpoint: An API Management endpoint for production SQL; Both endpoints; Endpoint1; Endpoint2
- Permission scope: Create, read, update, and delete permissions; Database owner permissions; Metadata-only permissions; Read permissions on mapped tables

**Correct answer:** Endpoint1 and Metadata-only permissions. The selected dropdown values are not visible in the screenshots, but the rationale below confirms both answers.

**Rationale (shown on screen):** The correct configuration uses the development MCP endpoint and metadata-only permissions because routine AI-assisted development should use the masked, nonproduction database and the developers need only object names, columns, and relationships. Browser sign-in with Microsoft Entra ID keeps activity attributable to the developer and avoids storing reusable secrets in the committed configuration. The production endpoint, both endpoints, or a production API endpoint would expose compliance-scoped data during routine development, and read, write, or owner permissions exceed the object-discovery requirement. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q36 (starttest.com, ITD version)

**Question**

You have a Microsoft Fabric workspace named Workspace1 that contains Warehouse1, a Fabric warehouse exposed by a Fabric data agent named Agent1, and Lakehouse1, a Fabric lakehouse exposed by a Fabric data agent named Agent2. Visual Studio Code has GitHub Copilot Chat enabled in Agent mode. An Azure MCP Server connection also exposes an Azure SQL database named Database1. You need to configure the chat session to generate T-SQL by using live metadata only from Warehouse1. The solution must meet the following requirements: use MCP-based database context; prevent Copilot from using Lakehouse1 or Database1. How should you configure the chat session? To answer, select the appropriate options in the answer area.

**Answer area (options and answers)**

- MCP server option: Microsoft Fabric MCP Server (options shown: Azure MCP Server; Microsoft Fabric MCP Server; SQL MCP Server)
- Active tools: Enable only Agent1 (options shown: Disable all MCP tools; Enable only Agent1; Enable only Agent2; Enable only Database1)

**Correct answers:** Microsoft Fabric MCP Server and Enable only Agent1.

**Rationale (shown on screen):** The correct configuration uses the Microsoft Fabric MCP Server and enables only Agent1 because the chat session must use live metadata from the Fabric warehouse while excluding the lakehouse and Azure SQL database tools. SQL MCP Server and Azure MCP Server would provide the wrong database context for the Fabric warehouse scenario, enabling Agent2 would expose the lakehouse, enabling Database1 would expose the Azure SQL database, and disabling all MCP tools would prevent Copilot from using the required metadata context.

Screen result: the correct answers are shown in the solution panel; the selected dropdown values were not captured separately. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

#### Starttest Q37 (starttest.com, ITD version)

**Question**

You have a GitHub repository for an Azure SQL-backed application. The repository contains T-SQL stored procedures, a C# data-access layer that builds SQL queries from request data, and GitHub Actions workflows that run during pull requests. You plan to update the repository-wide GitHub Copilot instruction file. You need to add instruction statements that constrain Copilot output. The solution must meet the following requirements: generated data-access code must prevent SQL injection; database-change pull requests must complete automated security validation before merge. Which instruction statements should you add? To answer, drag the appropriate instruction statements to the correct expectations. Each instruction statement may be used once, more than once, or not at all.

**Instruction statements**

- Bind external values as SQL parameters.
- Validate inputs before composing SQL text.
- Prefer stored procedures for database access.
- Run validation after deployment workflows complete.
- Require pull-request workflows to complete security scans.

**Answer area (targets)**

- Data-access instruction: Bind external values as SQL parameters.
- Pull-request instruction: Require pull-request workflows to complete security scans.

**Rationale (shown on screen):** The correct data-access instruction is to bind external values as SQL parameters because parameterization directly addresses SQL injection risk in generated query-building code. The correct pull-request instruction is to require security scans before merge because the validation must complete during the pull-request workflow, not after deployment. Input validation alone is not sufficient to prevent SQL injection, preferring stored procedures does not directly constrain generated query values, and post-deployment validation occurs too late to satisfy the merge requirement.

Verify this: the drop zones were not visible in the screenshots, so the answers are taken from the rationale. Objective: 1.4 Design and implement SQL solutions by using AI-assisted tools.

### Summary-only items

| # | Source | Question (summary) | Correct answer | Notes |
|---|---|---|---|---|
| 82 | certlibrary Q4 | Copilot and PII policy in Codespaces | Ask Copilot Chat to generate the stored procedure from schema details only |  |
| - | examtopics Q3 | Disable repository-level Copilot instructions for yourself | A: change Copilot Chat user settings in VS Code | 100% community vote |
| - | examtopics Q11 | Copilot in SSMS limited by developer permissions | B | Check against master |
| - | examtopics Q22 | GitHub MCP server over OAuth | B: MCP: add server, HTTP, https://api.githubcopilot.com/mcp/, save to workspace | 100% community vote |
| - | examtopics Q24 | Visual Studio GitHub MCP configuration file | B: .mcp.json with the GitHub MCP URL | 100% community vote |
