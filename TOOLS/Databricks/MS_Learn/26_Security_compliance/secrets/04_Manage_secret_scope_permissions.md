---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secrets/04_Manage_secret_scope_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/secrets/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secret management - Manage secret scope permissions

[← Manage secrets](<03_Manage_secrets.md>) · [Secret redaction →](<05_Secret_redaction.md>) · section 4/5 of [Secret management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use Databricks secrets to securely store and manage sensitive information like credentials, API keys, and tokens.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/secrets/](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, the user that creates the secret scopes is granted the MANAGE permission. This allows the scope creator to read secrets in the scope, write secrets to the scope, and manage permissions on the scope.

Note

Secret ACLs are at the scope level. If you use Azure Key Vault-backed scopes, users that are granted access to the scope have access to all secrets in the Azure Key Vault. To restrict access, use separate Azure key vault instances.

This section describes how to manage secret access control using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) (version 0.205 and above). You can also use the [Secrets API](https://docs.databricks.com/api/workspace/secrets). For secret permission levels, see [Secret ACLs](<../access_control/_index.md>)

### Grant a user permissions on a secret scope

To grant a user permissions on a secret scope using the Databricks CLI:

```bash
databricks secrets put-acl <scope-name> <principal> <permission>
```

Making a put request for a principal that already has an applied permission overwrites the existing permission level.

The `principal` field specifies an existing Azure Databricks principal. A user is specified using their email address, a service principal using its `applicationId` value, and a group using its group name. For more information, see [Principal](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-principal).

### View secret scope permissions

To view all secret scope permissions for a given secret scope:

```bash
databricks secrets list-acls <scope-name>
```

To get the secret scope permissions applied to a principal for a given secret scope:

```bash
databricks secrets get-acl <scope-name> <principal>
```

If no ACL exists for the given principal and scope, this request fails.

### Delete a secret scope permission

To delete a secret scope permission applied to a principal for a given secret scope:

```bash
databricks secrets delete-acl <scope-name> <principal>
```
