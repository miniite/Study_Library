---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial/03_Step_5_Create_a_row_filter_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC - Step 5: Create a row filter policy

[← Step 2: Create the customers table](<02_Step_2_Create_the_customers_table.md>) · [Step 6: Test your policy →](<04_Step_6_Test_your_policy.md>) · section 3/6 of [Tutorial: Configure ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Create an attribute-based access control (ABAC) policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a policy on an object, you must have `MANAGE` on the object or ownership of the object.
To add a UDF to a policy, you must have `EXECUTE` on the UDF and it must be in Unity Catalog.

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the `abac` catalog you created earlier.
3. Click the **Policies** tab.
4. Click **New policy**.
5. In **General**:

   - For **Name**, enter `hide_eu_customers`.
   - For **Description**, enter a description for your policy.
   - For **Applied to...**, search for and select the principals that the policy applies to. In this example, you can use the group **All account users**.
   - Leave **Except for...** blank.
   - For **Scope**, choose the `abac` catalog, and All schemas.

   ![Example ABAC row filter policy settings for the General section.](<../../_media/abac_tutorial_rlf_general_130f98_04be39.png>)
6. For **Purpose**, choose **Hide table rows**.
7. In **Conditions**, click **Select existing**. Then, click ![Function icon.](<../../_media/functionicon_08327f_579758.svg>) **Select function**.
8. In the **Select a function** menu, click the `abac` catalog, the `customers` schema, then the `is_not_eu_address` function you created earlier.
9. Click **Select**.

   ![Example ABAC row filter policy settings for the Conditions section.](<../../_media/abac_tutorial_rlf_conditions_853f3f_682326.png>)
10. Optionally, you can test your function by expanding **Test function** and providing an input. For example, entering `78 Berliner Str., Berlin, Germany E.U.` and clicking **Run test** correctly returns `FALSE (Hide row)`.

    ![Example ABAC row filter function test.](<../../_media/abac_tutorial_rlf_function_test_492255_8ef3c5.png>)
11. In **Function parameters**:

    - Choose **Map column to parameter if it has a specific tag**.
    - Search for `pii`. Select `pii : address`.

    ![Example ABAC row filter policy settings for the Function parameters section.](<../../_media/abac_tutorial_rlf_function_parameters_7e_b73ca0.png>)
12. Click **Create policy**.
