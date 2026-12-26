# Pending merge 4: starttest Q36 to Q45 (screenshot batch of 20)

Status: DRAFT, NOT TRANSCRIBED IN FULL. The question stems, options and answer-area text for these items have not been read from the screenshots. Only the correct answers and rationales recorded in the study guide and master are confirmed here. Do not merge until each block is re-transcribed from its screenshot.

Skipped as already present (checked by content): Q34 (master), Q35 phone regex (master Q27, complete), Q37 (repeat of first-set Q19, recursive CTE), Q41 (master Q25, partitioned index), Q43 (master Q20, Copilot in-scope context).

| Item | Target section | Replaces master row |
|---|---|---|
| Q36 inline TVF completion | 20 (functions and views) | 68 |
| Q38 closed-order items extraction | 1.3 advanced T-SQL | 69 |
| Q39 sequence for invoice numbers | 1.1 database objects | 70 |
| Q40 product code extraction | 1.3 advanced T-SQL | 71 |
| Q42 reusable rowset object | 20 (functions and views) | 72 |
| Q44 ReviewQueue constraints | 1.1 database objects | 73 |
| Q45 order-line view | 20 (functions and views) | replaces partial Starttest Q35 block |

---

#### Starttest Q36 (starttest.com, ITD version)

**Correct answers:** RETURNS TABLE; CROSS APPLY (call: `CROSS APPLY Sales.GetCustomerOrders(c.CustomerID, 1000.00) AS o`).

**Rationale (from study guide):** An inline table-valued function returns a rowset, and CROSS APPLY invokes it for each customer row, returning only customers with matching orders. A scalar return type cannot return a rowset, a multi-statement function needs a declared return table variable, INNER JOIN does not invoke the function per row, EXEC cannot be a rowset source here, and OUTER APPLY keeps customers with no matches.

Verify this: question stem and full answer area not transcribed.

---

#### Starttest Q38 (starttest.com, ITD version)

**Correct answer:** C (extract orderStatus and customer.id with JSON_VALUE; expand items with CROSS APPLY OPENJSON).

**Rationale (from study guide):** JSON_VALUE on the array gives no row expansion (A); OPENJSON on the root with scalar item paths gives no per-item rows (B); JSON_QUERY returns an object or array, not the scalar status (D).

Verify this: question stem and options not transcribed.

---

#### Starttest Q39 (starttest.com, ITD version)

**Correct answer:** B, a sequence.

**Rationale (from study guide):** A sequence is independent of any table, so both invoice tables can use it, and the application can fetch the next value before validation and insert; unused numbers are allowed. An identity column is tied to one table, a check constraint validates without generating, and a unique constraint prevents duplicates without generating values.

Verify this: question stem and options not transcribed.

---

#### Starttest Q40 (starttest.com, ITD version)

**Correct answer:** C: REGEXP_SUBSTR with case-insensitive matching, returning capture group 1.

**Rationale (from study guide):** Case-insensitive matching covers lowercase `sku`; capture group 1 returns only the code after the prefix. REGEXP_INSTR returns a position, case-sensitive matching misses lowercase prefixes, and the full match includes the prefix.

Verify this: question stem and options not transcribed.

---

#### Starttest Q42 (starttest.com, ITD version)

**Correct answer:** D, an inline table-valued function.

**Rationale (from study guide):** It accepts a parameter, returns a composable rowset, and needs no return table variable. A multi-statement table-valued function requires a declared return table variable, a stored procedure is not usable as a rowset source, and a view cannot accept the customer input.

Verify this: question stem and options not transcribed.

---

#### Starttest Q44 (starttest.com, ITD version, drag-and-drop)

**Correct answers:** `CHECK (Rating BETWEEN ...)` on Rating (the range is not confirmed: 0 to 5 or 1 to 5); `DEFAULT (0)` on HelpfulVotes.

**Rationale (from study guide):** CHECK (HelpfulVotes >= 0) validates but does not populate omitted values; DEFAULT (1) is the wrong value; DEFAULT (N'Pending') is the wrong data type for an integer column.

Open flag: Rating range unconfirmed. Question stem and placements not transcribed.

---

#### Starttest Q45 (starttest.com, ITD version)

**Correct answers:** o.UnitPrice in the LineAmount calculation; o.SoldToCustomerKey = c.CustomerKey in the customer join.

**Rationale (shown on screen, from master):** Line amounts should use the price recorded at order time, not the current catalog price. The join must use the sold-to customer, not the ship-to customer. Adding an active-customer condition can exclude historical lines.

Verify this: the dropdown selections were not visible in the captured images. The full statement text is not transcribed. This block replaces the partial Starttest Q35 block in the master once the full text is transcribed.
