---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tutorial/01_Prerequisites_Step_1_Create_a_gove"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Configure ABAC - Prerequisites + Step 1: Create a governed tag

[← overview](<_index.md>) · [Step 2: Create the customers table →](<02_Step_2_Create_the_customers_table.md>) · section 1/6 of [Tutorial: Configure ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Create an attribute-based access control (ABAC) policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Databricks Runtime 16.4 or above, or serverless compute.
- Account admin or workspace admin permissions (to create governed tags).
- To apply governed tags to columns (Step 3): the `ASSIGN` privilege on the governed tag (account admins have this by default) and the `APPLY TAG` privilege on the target table.
- `MANAGE` permission on the target catalog or schema.
- `EXECUTE` on the UDFs.

Compute running older runtimes cannot access tables secured by ABAC. As a temporary workaround, you can configure ABAC to apply only to a specific group. Add the users you want to restrict to that group. Users who are not in the group can still access the tables.

To create a governed tag, you must have the governed tag CREATE permission at the account level. Account and workspace admins have CREATE by default.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the ![Shield icon.](<../../_media/shieldicon_c07121_a04be1.svg>) **Govern** button.
3. In the dropdown menu, click **Governed Tags**.
4. Click **Create governed tag**.
5. Enter the tag key `pii`.
6. Enter a description for the governed tag.
7. Enter the allowed values for the tag: `ssn` and `address`. Only these values can be assigned to this tag key.

   ![Tutorial: create a tag policy.](<../../_media/create_tag_policy_abac_b546a2_960f21.png>)
8. Click **Create**.

Warning

Tag data is stored as plain text and may be replicated globally. Do not use tag names, values, or descriptors that could compromise the security of your resources. For example, do not use tag names, values or descriptors that contain personal or sensitive information.
