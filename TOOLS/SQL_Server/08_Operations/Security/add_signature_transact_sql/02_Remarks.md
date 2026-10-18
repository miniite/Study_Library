---
id: "TOOLS/SQL_Server/08_Operations/Security/add_signature_transact_sql/02_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ADD SIGNATURE (Transact-SQL) - Remarks

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Countersignatures →](<03_Countersignatures.md>) · section 2/4 of [ADD SIGNATURE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - ADD SIGNATURE adds a digital signature to a stored procedure, function, assembly, or DML-trigger.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The module being signed or countersigned and the certificate or asymmetric key used to sign it must already exist. Every character in the module is included in the signature calculation. This includes leading carriage returns and line feeds.

A module can be signed and countersigned by any number of certificates and asymmetric keys.

The signature of a module is dropped when the module is changed.

If a module contains an `EXECUTE AS` clause, the security ID (SID) of the principal is also included as a part of the signing process.

> **Caution**
> Module signing should only be used to grant permissions, never to deny or revoke permissions.

Data definition language (DDL) triggers and Inline table-valued functions can't be signed.

Information about signatures is visible in the `sys.crypt_properties` catalog view.

> **Warning**
> When you recreate a procedure for signature, all the statements in the original batch must match the recreated batch. If any portion of the batch differs, even in spaces or comments, the resultant signature is different.
