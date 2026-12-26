---
id: "Certifications/Azure_Certification/DP_800/05_Sample_Questions"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/DP_800"
tools: ["Azure", "SQL_Server"]
source: "https://youtu.be/jP38-a-waQA?t=700"
license: "Microsoft Reactor slides (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# DP-800 Sample Questions (from the Exam Tour)

[↑ DP-800 hub](<_index.md>) · [← Domain 3](<04_Domain3_AI_Capabilities.md>) · [Exam day →](<06_Exam_Day_and_Strategy.md>)

<!-- explainer:start -->
> The sample questions Microsoft showed in the Exam Tour, with the highlighted answer, why it is right and the note to revise. They come from the Microsoft Learn module knowledge checks: "the bare minimum you must get 100 % right", and the **easiest** style you will see. Real exam items wrap these facts in scenarios and case studies.
<!-- explainer:end -->

## What the style tells you

- Four options, often two look alike (DDL vs DML trigger). Identify the **keyword in the stem**.
- Even without knowing the topic you can eliminate answers by reading carefully (e.g. "external model" cannot be a model running *inside* the engine).
- Questions come from the *use case* angle: you may be given a design and have to know which trigger/function/index it needs.

## Domain 1

**Q1. Complex relationships, efficient traversal: which table type?** -> **Graph tables** (others: columnstore indexes, temporal tables). Revise: [Domain 1.1](<02_Domain1_Design_and_Develop.md#11-design-and-implement-database-objects>).

![Q graph tables](<_media/q_graph_tables.jpg>)

**Q2. Fabric SQL database: which feature automatically syncs changes to OneLake as Delta/Parquet?** -> **Automatic mirroring**.

**Q3. Which trigger fires when data is inserted, updated or deleted?** -> **DML trigger** (DDL = schema changes, logon = sessions).

![Q DML trigger](<_media/q_dml_trigger.jpg>)

**Q4. Simplify a multi-table join and expose only specific columns?** -> **View** (a procedure or scalar function does not behave as a queryable object).

![Q view](<_media/q_view.jpg>)

**Q5. Create a JSON object from key-value pairs?** -> **`JSON_OBJECT()`** (`JSON_VALUE` extracts a scalar, `JSON_QUERY` an object/array).

![Q JSON_OBJECT](<_media/q_json_object.jpg>)

**Q6. Verify a string is valid JSON?** -> **`ISJSON()`** (returns 1, 0 or NULL). The stem word "valid" is the clue.

![Q ISJSON](<_media/q_isjson.jpg>)

**Q7. GitHub Copilot feature that protects against harmful code generation?** -> **Content filtering** (not unrestricted repo access, not "encrypting generated code").

**Q8. Necessary condition for GitHub Copilot in SSMS 22?** -> **An active internet connection** for the AI model (no dedicated instance, no compatibility-mode requirement).

![Q Copilot SSMS](<_media/q_copilot_ssms_internet.jpg>)

## Domain 2 (answers from the session narration; slides without highlight not shown)

**Q9. Prevent unauthorised deletion/modification of audit logs?** -> **Immutable blob storage**.

**Q10. Always Encrypted: after creating the column master key in Key Vault, next step?** -> **Create a column encryption key protected by the CMK** (not TDE, not Dynamic Data Masking).

**Q11. Default isolation level in Azure SQL Database using row versioning so readers do not block writers?** -> **READ COMMITTED SNAPSHOT (RCSI)**.

**Q12. I/O latency under 2 ms and a free read-only replica for reporting: which tier?** -> **Business Critical** (not General Purpose, Hyperscale, DTU Standard).

**Q13. GitHub Actions action that deploys a DACPAC to Azure SQL and can auto-configure the runner firewall rule?** -> **`azure/sql-action`**.

**Q14. Database unit test expecting a SQL exception when a required parameter is NULL: which attribute?** -> **`[ExpectedSqlException]`**.

**Q15. Capture all database changes for auditing: which mechanism?** -> **Change Data Capture (CDC)** (vs Change Tracking, CES).

**Q16. Cost-efficient, auto-scaling hosting for Data API builder?** -> **Azure Container Apps**.

![Q Container Apps for DAB](<_media/q_container_apps_dab.jpg>)

## Domain 3

**Q17. Permission needed before a user can call `sp_invoke_external_rest_endpoint`?** -> **`EXECUTE ANY EXTERNAL ENDPOINT`**.

![Q execute any external endpoint](<_media/q_execute_any_external_endpoint.jpg>)

**Q18. Full-text predicate finding inflectional forms of a term?** -> the `FORMSOF(INFLECTIONAL, ...)` form of `CONTAINS`/`FREETEXT` (the session showed both predicates working).

**Q19. Vector search on a 500,000-row table, speed is the priority: which function?** -> **`VECTOR_SEARCH`** (index-based approximate search) rather than `VECTOR_DISTANCE`, `VECTOR_NORMALIZE` or `FREETEXTTABLE`.

![Q VECTOR_SEARCH](<_media/q_vector_search.jpg>)

**Q20. What is an external model in Azure SQL Database?** -> **A database object that stores metadata about an AI model endpoint.**

![Q external model](<_media/q_external_model.jpg>)

**Q21. Which data type stores embeddings?** -> **`VECTOR`** (also in SQL Server 2025).

![Q vector datatype](<_media/q_vector_datatype.jpg>)

## How to use these

1. Cover the answer, answer from memory, then check the domain note.
2. Aim for 100 % here before anything else; then use the official **practice assessment** (<https://aka.ms/DP800-PA>) for realistic difficulty.
3. For every miss, write the one-line reason and find the library note in the [study plan](<07_Study_Plan_and_Library_Map.md>).
