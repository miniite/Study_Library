---
id: "TOOLS/SQL_Server/08_Operations/Security/add_signature_transact_sql/03_Countersignatures"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ADD SIGNATURE (Transact-SQL) - Countersignatures

[← Remarks](<02_Remarks.md>) · [Examples →](<04_Examples.md>) · section 3/4 of [ADD SIGNATURE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - ADD SIGNATURE adds a digital signature to a stored procedure, function, assembly, or DML-trigger.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you execute a signed module, the signatures are temporarily added to the SQL token, but the signatures are lost if the module executes another module, or if the module terminates execution. A *countersignature* is a special form of signature. By itself, a countersignature doesn't grant any permissions. However, it allows signatures made by the same certificate or asymmetric key to be kept for the duration of the call made to the countersigned object.

For example, assume that user `Alice` calls procedure `ProcForAlice`, which calls procedure `ProcSelectT1`, which selects from table `T1`. Alice has `EXECUTE` permission on `ProcForAlice`, but doesn't have `EXECUTE` permissions on `ProcSelectT1` or `SELECT` permission on `T1`, and no ownership chaining is involved in this entire chain. Alice can't access table `T1`, either directly, or by using `ProcForAlice` and `ProcSelectT1`. Since we want Alice to always use `ProcForAlice` for access, we don't want to grant her permission to execute `ProcSelectT1`. How can we accomplish this scenario?

- If we sign `ProcSelectT1`, such that `ProcSelectT1` can access `T1`, then Alice can invoke `ProcSelectT1` directly and she doesn't have to call `ProcForAlice`.

- We could deny `EXECUTE` permission on `ProcSelectT1` to Alice, but then Alice can't call `ProcSelectT1` through `ProcForAlice`.

- Signing `ProcForAlice` wouldn't work by itself, because the signature is lost in the call to `ProcSelectT1`.

However, by countersigning `ProcSelectT1` with the same certificate used to sign `ProcForAlice`, the signature is kept across the call chain and is allowed access to `T1`. If Alice attempts to call `ProcSelectT1` directly, she can't access `T1`, because the countersignature doesn't grant any rights. [Example C](#c-access-a-procedure-using-a-countersignature) shows the Transact-SQL for this example.

![Screenshot of signature example.](<../../../_media/signing_and_countersignature_a7ac01.png>)

## Permissions

Requires `ALTER` permission on the object and `CONTROL` permission on the certificate or asymmetric key. If an associated private key is protected by a password, the user also must have the password.
