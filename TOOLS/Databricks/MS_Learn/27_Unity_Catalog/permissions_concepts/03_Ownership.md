---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/permissions_concepts/03_Ownership"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog permissions model concepts - Ownership

[← Privileges](<02_Privileges.md>) · [Privilege inheritance →](<04_Privilege_inheritance.md>) · section 3/4 of [Unity Catalog permissions model concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how the Unity Catalog permissions model works, including the object hierarchy, privileges, ownership, usage privileges, and inheritance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every securable object in Unity Catalog has an owner. The owner can be a user, service principal, or group. The principal that creates an object becomes its initial owner.

Ownership has a special denotation in Unity Catalog. Object owners can automatically perform all capabilities on the object they own. However, Azure Databricks doesn't explicitly grant the `ALL PRIVILEGES` privilege to the owner. This means you won't see `ALL PRIVILEGES` returned when listing permissions using the Databricks API or with a [`SHOW GRANTS` command](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-show-grant).

Ownership doesn't inherit downward in Unity Catalog. However, object owners do automatically have the ability to manage all child objects. For example, if you own a catalog, you don't automatically own the child schemas within the catalog, but you can manage all child schemas. Similar to owners having all capabilities on their object without explicitly having `ALL PRIVILEGES`, Azure Databricks also doesn't explicitly grant the `MANAGE` privilege in this case.

Object owners can perform other important operations on the object, including granting and revoking permissions, transferring ownership, and dropping the object.

Note

To avoid accidental data exfiltration, schema owners do not have the `EXTERNAL USE SCHEMA` privilege by default and external location owners do not have the `EXTERNAL USE LOCATION` privilege by default. See [Enable external data access to Unity Catalog](<../../06_Data_guides/admin.md>).

To summarize, the owner of an object can do the following:

| Capability | Description |
| --- | --- |
| All object capabilities | Owners automatically have all capabilities on the object they own. This is functionally the same as having `ALL PRIVILEGES`, but Azure Databricks doesn't explicitly assign `ALL PRIVILEGES` to owners. |
| Manage child objects | Owners automatically get the ability to manage all child objects. This is functionally the same as having the `MANAGE` privilege on all child objects, but Azure Databricks doesn't explicitly assign the `MANAGE` privilege to owners. |
| Grant and revoke permissions | Owners can grant and revoke privileges on the object to users and groups |
| Transfer ownership | Owners can transfer ownership of their object to another principal |
| Drop objects | Owners can delete the objects they own |

For information about how to view and transfer ownership, see [Manage object ownership](<../manage_privileges/_index.md>).

### Ownership versus the `MANAGE` privilege

The `MANAGE` privilege grants a user the ability to grant and revoke privileges on the object. It does not grant the user all privileges on the object. However, users with `MANAGE` can explicitly grant themselves data access privileges such as `SELECT`.

In contrast, object owners have all capabilities on their object by default. Because ownership doesn't inherit downward to child objects, owners still require explicit grants on those child objects.

Usage privilege requirements are the same for both: owners and users with `MANAGE` need the appropriate usage privileges on the object's parent containers, but not on the object itself. See [Usage privilege requirements for `MANAGE`](#manage-usage-requirements).

The following table summarizes the key differences between ownership and the `MANAGE` privilege:

| Capability | Owner | `MANAGE` privilege |
| --- | --- | --- |
| All capabilities on the object | Yes, all capabilities are *implied*. This is different from explicitly having `ALL PRIVILEGES`. See [Ownership](#ownership). | No, privileges must be granted separately. Users with `MANAGE` can grant themselves these privileges. |
| Grant and revoke privileges on the object | Yes | Yes |
| Transfer ownership | Yes | Yes |
| Drop the object | Yes | Yes |
| Ability to manage child objects | Yes, manage capabilities on child objects are *implied*. See [Ownership](#ownership). | Yes, the `MANAGE` privilege is explicitly granted on child objects. |
| Requires usage privileges | No | Requires the appropriate usage privileges on the parent containers above the object where `MANAGE` is granted, but not on the object itself. `MANAGE` on a catalog requires no usage privileges. |
| Number of principals | Only one principal (user, service principal, or group) | Can be granted to multiple principals |

To avoid accidental privilege escalation, the `ALL PRIVILEGES` privilege doesn't include the `MANAGE` privilege.
