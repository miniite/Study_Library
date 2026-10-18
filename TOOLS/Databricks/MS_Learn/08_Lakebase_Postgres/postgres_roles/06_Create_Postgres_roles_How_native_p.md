---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/06_Create_Postgres_roles_How_native_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Create Postgres roles - How native password roles are stored

[← Create Postgres roles - How to obtain a password](<05_Create_Postgres_roles_How_to_obtai.md>) · [View Postgres roles →](<07_View_Postgres_roles.md>) · section 6/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

However you create a native Postgres password role, its password is never stored in plaintext. The compute node's Postgres core stores a SCRAM-SHA-256 verifier, computed server-side (the compute default is `password_encryption = scram-sha-256`). When Lakebase generates the password for you (the UI, Python SDK, REST API, and CLI paths), the control plane also retains a KMS-encrypted copy of the credential, which is what lets the UI display or reset the password later. Passwords you set with SQL aren't retained this way: only the verifier is stored.

- **UI:** Azure Databricks generates the password server-side, computes the verifier, and displays the generated password once. Copy it then, because it isn't shown again.
- **Python SDK, REST API, and CLI:** Azure Databricks generates the password server-side and computes the verifier, but does not return the password in the response. To obtain a usable password, use SQL at create time or the UI **Reset password** flow. See [How to obtain a password](#get-password). These paths don't accept a password you supply.
- **SQL:** when you run `CREATE ROLE role_name WITH LOGIN PASSWORD 'your_secure_password';` (or `psql`'s `\password`), you provide the plaintext and the server hashes it into the verifier.

You never need to hash a password yourself.
