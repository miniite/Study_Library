---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/01_Add_SQL_examples_and_instructions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Add SQL examples and instructions

[← overview](<_index.md>) · [Build a knowledge store →](<02_Build_a_knowledge_store.md>) · section 1/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can add sample SQL queries, Unity Catalog functions, and plain-text instructions to help generate accurate responses. Click **Configure**. Use the **Examples** tab to manage example queries, filters, measures, fields, and joins. You can search for examples by keyword or example type.

![The Examples tab of the Configure panel, showing a searchable list of example queries, measures, and joins with a filter for example type.](<../../_media/examples_tab_4b1cbc_c32281.png>)

Each Genie Agent has two separate limits:

- **Instructions (100 per agent)**: Each example SQL query, each SQL function, and the entire **General instructions** text block each count as one instruction.
- **Knowledge store snippets (200 per agent)**: Table descriptions, join relationships, and SQL expressions (measures, filters, and dimensions) share this limit. See  [View columns](#view-columns),  [Define join relationships](#join-overview), and [Define SQL expressions](#sql-expressions).

A Genie Agent aims to provide consistent and predictable responses based on clear and precise guidance. Because Genie operates in a nondeterministic manner, it's important to make the guidance free from conflicting or ambiguous information to minimize the risk of undesirable responses. When setting up the agent, a key task is to review and resolve any inconsistencies. This helps to achieve reliable results.

### Add example SQL queries and functions

Use the **Examples** tab to add the following:

- **Example queries (Recommended):** Example SQL queries help Genie generate the correct SQL to answer common user questions. Queries can be static or parameterized. For each example SQL query, provide the SQL and use the most typical phrasing of the user's question as the title. This improves Genie's ability to match prompts to the example. Genie can either use the example query directly or learn from it to handle similar questions. Users with CAN EDIT privileges in the agent can view the query used to generate the response, which helps with troubleshooting and refinement.
- **SQL functions:** For questions that cannot be answered with a static or parameterized SQL query, you can register a custom function to Unity Catalog. Functions can be shared across your teams and used by Genie to answer specific questions. To learn more about using SQL functions in your Genie Agent, see [Trusted assets](#trusted-assets).

### How Genie uses example queries

Example queries show Genie how to use the available data to answer questions. Enter a sample question into the text field, and then enter a SQL query that answers that question. Write the sample question the way a user would naturally ask it. When Genie receives a matching question, it can use the example query directly to provide an answer. When Genie gets a similar question, it uses clues from the example query to learn and structure the SQL provided in the response. Focus on providing samples that highlight logic that is unique to your organization and data, as in the following example:

```sql
  -- Return our current total open pipeline by region.
  -- Opportunities are only considered pipelines if they are tagged as such.
  SELECT
    a.region__c AS `Region`,
    sum(o.amount) AS `Open Pipeline`
  FROM
    sales.crm.opportunity o
    JOIN sales.crm.accounts a ON o.accountid = a.id
  WHERE
    o.forecastcategory = 'Pipeline' AND
    o.stagename NOT ILIKE '%closed%'
  GROUP BY ALL;
```

#### Add query parameters

Parameterized example queries allow agent users to specify a value that is inserted into the query at runtime. With parameters, Genie can take specific inputs from user questions and reuse the structure of an example query to provide verified answers.

To add a parameter to a query:

1. Place your cursor where you want to insert the parameter.
2. Click **Add parameter**.

   This creates a new parameter with the default name `parameter`. To change the name, replace it in the query editor. You can also add a parameter by typing a colon followed by a parameter name (`:parameter_name`) directly in the editor.

To edit a parameter, click ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) next to the parameter name. A **Parameter details** dialog includes the following options:

- **Keyword**: The keyword representing the parameter in the query. You can only change it by editing the query text directly.
- **Data type**: Supported types include **String**, **Date**, **Date and Time**, **Decimal**, and **Integer**. The default is **String**.
- **Comment**: A description of the possible values or limits for the parameter. Use this to provide context that helps Genie select the correct value.

Note

If the input value does not match the selected type, Genie treats it as the incorrect type, which can lead to inaccurate results.

In chat mode, when the exact text of a parameterized query is used in a response, Genie provides a verified answer. See [Trusted assets](#trusted-assets).

#### Trusted assets

Trusted assets are example SQL queries and SQL functions that provide verified answers to questions you anticipate from users. When Genie uses a trusted asset to answer a question, it provides a verified answer, giving agent users an extra layer of confidence in the result's accuracy.

Trusted assets include:

- **Parameterized example SQL queries**: In chat mode, when the exact text of a parameterized query is used to generate a response, Genie provides a verified answer. Agent users can edit the parameter value and rerun the query. See [Add query parameters](#add-query-parameters).
- **SQL functions**: SQL functions registered in Unity Catalog can be added to a Genie Agent. See [How does Genie use SQL functions?](#how-does-genie-use-sql-functions).

Users with at least CAN EDIT permission on a Genie Agent can add or remove trusted assets. Agent users must have `EXECUTE` permission on any SQL functions used as trusted assets.

#### Provide usage guidance

You can provide Genie additional context to explain when an example query is particularly relevant.

![Usage guidance text entry.](<../../_media/usage_guidance_6b0acf_902ebd.png>)

To add usage guidance:

1. Click **Configure** > **Examples** to access the list of example queries.
2. Click an example query.
3. Click **Usage guidance** near the bottom of the screen.
4. Enter details about how and when to use this example query.

### How does Genie use SQL functions?

SQL functions are useful when a question involves complex logic that cannot be captured with a static or parameterized query. They are stored in Unity Catalog and can be called by Genie using user-supplied parameters. Genie supports both scalar functions, which return a single value, and table-valued functions, which return a table of rows. Genie cannot view or modify the SQL used in the function, making this approach well-suited for logic that should not be surfaced or changed. For guidance on registering a function in Unity Catalog, see [Create a SQL table function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function#create-a-sql-table-function) and [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../../23_Developers/unity_catalog/_index.md>).

When a SQL function is attached to an agent, you can view the function's description alongside it.

### Provide instructions

Click the **Text** tab to write plain text instructions that help Genie understand how to respond to specific questions about your business. You can format the instructions as a single comprehensive note or categorize them by topic for better organization.

Instructions help guide Genie's responses so that it can process the unique jargon, logic, and concepts in a given domain. General text instructions apply to all prompts. If an instruction is relevant only to a subset of prompts, it should be included as an example query or function, or documented in the relevant table as comments or metadata. Text instructions are *only* for context that should be applied globally and do not fit into the other formats.

The following example includes information you could include in general instructions:

```
- **Company-specific business information**:
  - Fiscal year starts in February, for example fiscal year 26 or FY26 is February 1, 2026 through January 31, 2027
- **Formatting**:
  - Always respond in Spanish
  - If no other specification exists, round all decimals to two places
  - Omit commas in results for any column including "Id" or "id" or "\_id"
```
