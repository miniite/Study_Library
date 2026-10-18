---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/10_Separation_of_duties_and_permissio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Separation of duties and permissions

[← Policies - Tag introspection functions](<09_Policies_Tag_introspection_functio.md>) · [Benefits of ABAC →](<11_Benefits_of_ABAC.md>) · section 10/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Setting up ABAC involves several steps, each with its own permission requirements. Organizations can distribute these tasks across specialized groups depending on how they choose to separate duties. For example, an organization can define a tag taxonomy centrally, then have data stewards classify data, governance admins write policies, data creators create objects within governed scopes, and data consumers access the governed objects.

![Separation of duties for ABAC](<../../_media/abac_separation_of_duties_eb7a2f_061e48.png>)

1. **Create the tag taxonomy.** Define the governed tag keys and their allowed values before anyone applies them or writes policies. For example, create a `sensitivity` tag with controlled values (`public`, `internal`, `confidential`, `restricted`) or a `pii` tag with values like `ssn`, `email`, and `phone_number`. See [Standardize attributes and naming](<../best_practices.md#tag-standards>) for recommendations on naming conventions and taxonomy design.

   - Required permissions: Account admin, or a user with `CREATE` permission for tags at the account level.
2. **Tag data assets.** A data steward, data creator, or AI classification system applies governed tags to Unity Catalog securable objects such as catalogs, schemas, tables, columns, models, and volumes. For example, tag columns that contain personally identifiable information with `pii : ssn`, or tag a model with `lifecycle : production`. Correct tagging is the essential first step for ABAC policies to apply.

   - Required permissions: `ASSIGN` on the tag, and `APPLY TAG` on the object.

Warning

Tagging is a security boundary. If a user can change tags on a data asset, they can change which policies apply to it. Organizations should control who can apply tags and audit tag changes.

3. **Create a policy.** A governance admin creates a policy at a scope, such as a catalog or schema. The policy specifies who it applies to, what conditions it evaluates, and the action to apply, such as a row filter, a column mask, or a privilege grant.

   - Required permissions: `MANAGE` permission or object ownership on the securable object where the policy is attached. For row filter and column mask policies, also `EXECUTE` privilege on the UDF.
4. **Create data objects.** Data creators create securable objects such as tables, models, or volumes within the scopes to which they were granted access. New objects inherit tags from parent catalogs and schemas. Data creators also have `APPLY TAG` automatically on objects they create, so they can apply additional tags. Alternatively, they can rely on [automatic data classification](<../data_classification/_index.md>) to handle tagging. If an organization relies on data creators to tag their own objects, it should establish clear tagging practices. Data creators do not need to configure any access controls if policies are set at higher levels, which Azure Databricks recommends.

   - Required permissions: `CREATE TABLE` or other relevant creation privileges on the parent object.
5. **Access governed objects.** When a user attempts to access a securable object within a policy's scope, Unity Catalog evaluates applicable policies automatically. For row filter and column mask policies, the user sees filtered or masked data if the table or columns match the policy's conditions and the user is not exempt. For GRANT policies, the user gains the granted privilege if the conditions match and the user is in `TO` and not in `EXCEPT`.

   - Required permissions: For row filter and column mask policies, users must be granted permissions on the table, such as `SELECT`, through a direct object grant. These policies filter records or mask columns for tables the user can already access. They do not grant permissions on their own. GRANT policies grant the privilege themselves and union with any direct grants on the same securable.
