---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/08_Function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Function

[← Volume](<07_Volume.md>) · [Service →](<09_Service.md>) · section 8/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [schema](#schema), a **function** is a securable object in Unity Catalog that represents reusable, executable logic. Functions include user-defined functions (UDFs), stored procedures, and registered models (MLflow models registered in Unity Catalog).

- **User-defined functions (UDFs)** are custom functions written in SQL or Python that can be called in SQL queries and notebooks. See [What are user-defined functions (UDFs)?](<../../23_Developers/udf/_index.md>).
- **Stored procedures** are user-defined routines that execute a sequence of SQL statements and may include side effects such as inserting or updating data.
- **Registered models** are MLflow machine learning models registered in Unity Catalog. In Unity Catalog, registered models are implemented as a type of function. See [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).

The following table summarizes important details about functions:

| Detail | Description |
| --- | --- |
| Usage privileges | To execute a function or load a registered model, a user must have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema ([usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)), in addition to `EXECUTE` on the function. |
| The `EXECUTE` privilege | Granting `EXECUTE` to a user on a function allows them to call the function and view its definition and metadata. For registered models, `EXECUTE` also allows the user to view metadata for all versions of the registered model and to download model files. |
| Inheritance | `EXECUTE` granted at the schema or catalog level applies to all current and future functions in that schema or catalog. See [Privilege inheritance](<../permissions_concepts/_index.md>). |

### Model

A **model** is a versioned or unversioned AI model stored in Unity Catalog. A model is a container that can hold multiple versions. If you use MLflow to train the model, the artifacts and metadata for each training run are stored as **model versions** within it.

The permissions model for registered models is the same as that of functions. The following additional privileges apply specifically to models:

- `APPLY TAG`: Allows adding and editing tags on a model and its versions. The user must also have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema.
- `CREATE MODEL VERSION`: Allows a user to register new versions of a model without granting the ability to execute, modify, or add tags to the model. The user must also have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema.

Creating a model requires the `CREATE MODEL` privilege on the parent schema or catalog. Granting `CREATE MODEL` on a catalog allows creating models in any schema in that catalog.

For more information about models, see [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).
