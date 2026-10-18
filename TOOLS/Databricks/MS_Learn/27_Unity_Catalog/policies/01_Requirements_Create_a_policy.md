---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policies/01_Requirements_Create_a_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage row filter and column mask policies - Requirements + Create a policy

[← overview](<_index.md>) · [Requirements + Create a policy - Catalog Explorer →](<02_Requirements_Create_a_policy_Catal.md>) · section 1/10 of [Create and manage row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Create, edit, view, and delete ABAC row filter and column mask policies in Unity Catalog using Catalog Explorer, SQL, and REST APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

Modifying policies (create, edit, delete) requires `MANAGE` on the securable object or object ownership. Viewing policies (show, describe) requires `READ METADATA` or `MANAGE` on the securable object, or object ownership. Creating a policy also requires the following:

- Databricks Runtime 16.4 or above, or serverless compute. See [Compute requirements](<../requirements_2c7fc2/01_Compute_requirements.md#compute-requirements>).
- For the filtering or masking logic, a user-defined function (UDF) in Unity Catalog that you have `EXECUTE` on, or a SQL function that you define inline when creating the policy.
- Governed tags applied to target objects. See [Governed tags](<../governed_tags/_index.md>).

You can create a policy using the Catalog Explorer UI, the [`CREATE POLICY`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-policy) SQL statement, or the Azure Databricks REST APIs, SDKs, and Terraform.

To create a policy, you must have `MANAGE` on the securable object where the policy is attached (catalog, schema, or table) or own the securable object, and `EXECUTE` on the UDF that implements the filtering or masking logic. To attach a policy at the metastore level, you must be a metastore admin. See [Metastore-level ABAC policies (Beta)](<../metastore_policies/_index.md>).
