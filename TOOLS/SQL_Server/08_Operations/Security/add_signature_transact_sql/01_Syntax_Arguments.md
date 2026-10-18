---
id: "TOOLS/SQL_Server/08_Operations/Security/add_signature_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ADD SIGNATURE (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Remarks →](<02_Remarks.md>) · section 1/4 of [ADD SIGNATURE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - ADD SIGNATURE adds a digital signature to a stored procedure, function, assembly, or DML-trigger.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/add-signature-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
ADD [ COUNTER ] SIGNATURE TO module_class::module_name
    BY <crypto_list> [ , ...n ]

<crypto_list> ::=
    CERTIFICATE cert_name
    | CERTIFICATE cert_name [ WITH PASSWORD = 'password' ]
    | CERTIFICATE cert_name WITH SIGNATURE = signed_blob
    | ASYMMETRIC KEY Asym_Key_Name
    | ASYMMETRIC KEY Asym_Key_Name [ WITH PASSWORD = 'password' ]
    | ASYMMETRIC KEY Asym_Key_Name WITH SIGNATURE = signed_blob
```

#### *module_class*

The class of the module to which the signature is added. The default for schema-scoped modules is `OBJECT`.

#### *module_name*

The name of a stored procedure, function, assembly, or trigger to be signed or countersigned.

#### CERTIFICATE *cert_name*

The name of a certificate with which to sign or countersign the stored procedure, function, assembly, or trigger.

#### WITH PASSWORD = '*password*'

The password that is required to decrypt the private key of the certificate or asymmetric key. This clause is only required if the private key isn't protected by the database master key.

#### SIGNATURE = *signed_blob*

Specifies the signed, binary large object (BLOB) of the module. This clause is useful if you want to ship a module without shipping the private key. When you use this clause, only the module, signature, and public key are required to add the signed binary large object to a database. *signed_blob* is the blob itself in hexadecimal format.

#### ASYMMETRIC KEY *Asym_Key_Name*

The name of an asymmetric key with which to sign or counter-sign the stored procedure, function, assembly, or trigger.
