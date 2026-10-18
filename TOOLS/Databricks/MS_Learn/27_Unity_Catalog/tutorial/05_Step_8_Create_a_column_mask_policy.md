---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial/05_Step_8_Create_a_column_mask_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC - Step 8: Create a column mask policy

[← Step 6: Test your policy](<04_Step_6_Test_your_policy.md>) · [Step 9: Test your policy →](<06_Step_9_Test_your_policy.md>) · section 5/6 of [Tutorial: Configure ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Create an attribute-based access control (ABAC) policy in Unity Catalog.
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

   - For **Name**, enter `mask_ssn`.
   - For **Description**, enter a description for your policy.
   - For **Applied to...**, search for and select the principals that the policy applies to. In this example, you can use the group **All account users**.
   - Leave **Except for...** blank.
   - For **Scope**, choose the `abac` catalog, and All schemas.

   ![Example ABAC column mask policy settings for the General section.](<../../_media/abac_tutorial_clm_general_f6111b_6f1fbd.png>)
6. For **Purpose**, choose **Mask column data**.
7. In **Conditions**:

   - Choose **Mask column if it has specific tag**. Search for `pii` and select `pii : ssn`.
   - Click **Select existing**. Then, click ![Function icon.](<../../_media/functionicon_08327f_579758.svg>) **Select function**.
   - In the **Select a function** menu, click the `abac` catalog, the `customers` schema, then the `mask_ssn` function you created earlier.
8. Click **Select**.

   ![Example ABAC column mask policy settings for the Conditions section.](<../../_media/abac_tutorial_clm_conditions_6e8117_a9c7c9.png>)
9. Optionally, you can test your masking function by expanding **Test function** and providing an input. For example, entering `901-234-5678` and clicking **Run test** correctly returns `***-**-****`.

   ![Example ABAC column mask function test.](<../../_media/abac_tutorial_clm_function_test_7983b6_fe37d6.png>)
10. Click **Create policy**.
