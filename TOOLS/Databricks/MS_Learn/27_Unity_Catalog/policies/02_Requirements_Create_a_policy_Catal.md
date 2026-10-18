---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policies/02_Requirements_Create_a_policy_Catal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage row filter and column mask policies - Requirements + Create a policy - Catalog Explorer

[← Requirements + Create a policy](<01_Requirements_Create_a_policy.md>) · [Requirements + Create a policy - SQL →](<03_Requirements_Create_a_policy_SQL.md>) · section 2/10 of [Create and manage row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Create, edit, view, and delete ABAC row filter and column mask policies in Unity Catalog using Catalog Explorer, SQL, and REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object that determines the policy scope, such as a catalog, schema, or table.
3. Click the **Policies** tab.
4. Click **New policy**.
5. Complete the **Policy identification** section. The following table summarizes each field:

   | Field | Description | Example |
   | --- | --- | --- |
   | **Name** | A name for the policy. Must be unique among all policies defined on the same securable object. | `hide_eu_customers`, `mask_ssn` |
   | **Description** | Optional. A description for the policy. Appears in audit logs and helps administrators understand policy intent. | `Restrict EU customer rows from US analysts`, `Mask SSN for all account users` |
6. Complete the **Principals and scope** section. The following table summarizes each field:

   | Field | Description | Example |
   | --- | --- | --- |
   | **Applied to...** | The users, groups, or service principals subject to the policy. When these principals query tables in scope, the row filter or column mask is applied. To apply the policy to all principals in the account, select `All account users`. | `us_analysts`, `All account users` |
   | **Except for** | Principals exempt from the policy. Exempt principals are not subject to filtering or masking and see the full, unmodified data. | `admins`, `compliance_team` |
   | **Scope** | The securable object where the policy is attached. The policy evaluates against all tables within the selected scope. Select a catalog, schema, or table. To attach a policy across every catalog in the metastore, create it from the metastore view. See [Metastore-level ABAC policies (Beta)](<../metastore_policies/_index.md>). Azure Databricks recommends attaching policies at the highest applicable level. | Select catalog `prod`, then select schema `customers`. |
   | **Table condition** | Determines which tables within the scope the policy applies to. **No condition**: Applies the policy to all tables in scope. **Tables matching any of these tags**: Applies the policy to the specified list of tag keys or tag key-value pairs. Tables that have any of these match the policy. **Tables matching a custom expression**: You can build a boolean expression using `has_tag` and `has_tag_value`, combined with `AND`, `OR`, and `NOT` for more complex matching logic. Applies the policy to tables where the expression evaluates to `TRUE` and matches the policy. If a table in scope does not match the condition, the policy does not apply to that table. | Select **Tables matching any of these tags**, then choose tag key `sensitivity` with value `high` to restrict the policy to sensitive tables only. |

   ![Example ABAC policy settings for the Principals and scope section.](<../../_media/abac_ui_principals_and_scope_b5b710_df57eb.png>)
7. For **Policy type**, choose the type of access control to enforce:

   | Option | Description | Use when |
   | --- | --- | --- |
   | **Row filter** | Creates a row filter policy. The UDF evaluates each row and returns a boolean. Rows where the UDF returns `FALSE` are excluded from query results. | Access depends on the values in each row, such as filtering by the values in a column that contains geographic regions. |
   | **Column mask** | Creates a column mask policy. The UDF takes the column value as input and returns the original or a masked version. The return type must be castable to the target column's data type. | You need to redact sensitive fields, such as SSNs, phone numbers, or email addresses, while still allowing the principal to query the table. |
8. The next few sections depend on your **Policy type** selection. Expand the section that matches your selection:

   Row filter

   In the **Row filter function** section, choose how to specify the row filter function:

   - **Select existing**: Select a UDF already defined in Unity Catalog. The UDF evaluates each row and returns a boolean. Rows where the function returns `FALSE` are excluded from query results. You must have `EXECUTE` on the UDF.
   - **Create**: Define a SQL function to use as the row filter logic.

   ![Example ABAC row filter policy settings for the Row filter function section.](<../../_media/abac_ui_row_filter_function_eu_e9e4e5_73837e.png>)

   In the **Function inputs** section, provide a value for each function parameter. Each input can be a column matched by tags, a column matched by a custom expression, or a constant value.

   ![Example ABAC settings for the Function inputs section.](<../../_media/abac_ui_function_inputs_eu_00353a_779f5b.png>)

   Column mask

   In the **Column conditions** section, choose how to identify the columns to mask:

   - **Columns matching any of these tags**: Specify a list of tag keys or tag key-value pairs. Columns that have any of these are masked by the policy.
   - **Columns matching a custom expression**: Build a boolean expression using `has_tag` and `has_tag_value`, combined with `AND`, `OR`, and `NOT` for more complex matching logic. Columns where the expression evaluates to `TRUE` are masked.

   ![Example ABAC column mask policy settings for the Column conditions section.](<../../_media/abac_ui_column_conditions_ssn_704433_dcf449.png>)

   Then, choose the **Masking function** to apply to the matched columns:

   - **Select existing**: Select a UDF already defined in Unity Catalog. The UDF returns the original or masked value. The return type must be castable to the target column's data type. You must have `EXECUTE` on the UDF.
   - **Create**: Define a SQL function to use as the column masking logic.

   ![Example ABAC column mask policy settings for the Masking function section.](<../../_media/abac_ui_masking_function_ssn_b413a9_b4686e.png>)

   In the **Function inputs** section, provide a value for each additional function parameter. Each input can be a column matched by tags, a column matched by a custom expression, or a constant value.

   This example uses a constant value of `4` to show the last 4 characters of the SSN.

   ![Example ABAC column mask policy settings for the Function inputs section.](<../../_media/abac_ui_function_inputs_ssn_926e86_512f2d.png>)
9. Click **Create policy**.
