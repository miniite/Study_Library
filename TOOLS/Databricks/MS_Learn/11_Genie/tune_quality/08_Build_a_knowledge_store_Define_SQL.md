---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/08_Build_a_knowledge_store_Define_SQL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Build a knowledge store - Define SQL expressions

[← Build a knowledge store - Define join relationships](<07_Build_a_knowledge_store_Define_joi.md>) · [Build a knowledge store - Knowledge mining recommendations →](<09_Build_a_knowledge_store_Knowledge.md>) · section 8/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![The Examples tab of the Configure panel, showing measures and other SQL expressions alongside example queries, with a filter for example type.](<../../_media/examples_tab_4b1cbc_c32281.png>)

In the authoring experience, SQL expressions are grouped with example SQL queries so you can define and manage both in one place. See [Add example SQL queries and functions](#example-queries).

SQL expressions provide a structured, guided way to teach Genie about common business terms such as KPIs, attributes, and conditions. Genie then uses these definitions when a user asks about these business terms.

SQL expressions complement [example SQL queries](#example-queries), specified in instructions. SQL expressions define reusable business concepts, but example SQL queries are more helpful for teaching Genie how to approach common user prompt formats. For example, if users commonly ask for "a breakdown of performance", an example SQL query can show that this means closed sales by region, sales rep, and manager.

SQL expressions work best when you need to:

- Provide structured definitions for KPIs and metrics, such as profit margin or conversion rate
- Give Genie explicit context about how to calculate important values
- Define additional fields for the data set, such as month or customer segment
- Teach Genie filters for business conditions, such as large orders or orders before a specific time

#### SQL expression types

You can define the following types of SQL expressions:

- **Filters**: Common filtering conditions. Define the name, SQL filter logic, and synonyms.
- **Measures**: Key performance indicators (KPIs) and metrics. Define the name, SQL calculation, and synonyms.
- **Fields**: Attributes for grouping and analyzing data. Define the name, SQL expression, and synonyms.

To add a SQL expression:

1. Click **Configure** > **Examples**.
2. Click **Add**. Select **Filter**, **Measure**, or **Field**.
3. In the **Name** field, enter a name for the expression.
4. In the **Code** field, enter the SQL expression.
   - Filter expressions evaluate to a boolean condition.
   - Measure expressions calculate an aggregation over multiple rows in the table.
   - Field expressions alter the value of each row from the existing data.
5. In the **Synonyms** field, enter common ways that users might refer to the expressions colloquially.
6. In the **Instructions** field, enter specific instructions that tell Genie what the expression is for and how to work with it.

#### SQL expression examples

The following examples show one expression of each type. Defining business logic as SQL expressions produces more consistent results than text instructions, because Genie applies the logic exactly as written rather than interpreting it from natural language.

**Filter: High-value orders**

- **Name**: High-value orders
- **Code**: `orders.amount > 10000`
- **Synonyms**: large orders, big deals, significant orders
- **Instructions**: Apply when users ask about large or high-value orders. The threshold is $10,000.

**Measure: Win rate**

- **Name**: Win rate
- **Code**: `COUNT(CASE WHEN stage = 'Closed Won' THEN 1 END) / NULLIF(COUNT(*), 0)`
- **Synonyms**: close rate, conversion rate
- **Instructions**: Returns the fraction of opportunities that are won. Results are a decimal between 0 and 1; multiply by 100 to display as a percentage.

**Field: Deal size**

- **Name**: Deal size
- **Code**: `CASE WHEN amount < 10000 THEN 'Small' WHEN amount < 50000 THEN 'Medium' ELSE 'Large' END`
- **Synonyms**: deal tier, contract size, opportunity size
- **Instructions**: Groups opportunities into Small, Medium, or Large based on dollar amount. Use when users ask to break down results by deal size.
