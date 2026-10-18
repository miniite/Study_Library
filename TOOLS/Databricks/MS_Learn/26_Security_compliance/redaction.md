---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/redaction"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/redaction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Credential redaction

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/redaction)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Azure Databricks redacts access keys and credentials in logs
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/redaction](https://learn.microsoft.com/en-us/azure/databricks/security/keys/redaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides an overview of how Azure Databricks redacts access keys and credentials in logs.

## Credential redaction overview

Credential redaction is a critical security practice that involves masking sensitive information, such as passwords or API keys, to prevent unauthorized access. Azure Databricks redacts keys and credentials in audit logs and log4j Apache Spark logs to protect your data from information leaking. Azure Databricks automatically redacts cloud credentials and credentials in URI. Redaction is based on the value retrieved from the secret, regardless of the variable or context in which it's used.

For some credential types, Azure Databricks adds a `hash_prefix`, which is a short code generated from the credential using a method called MD5. This code is used to check that the credential is valid and hasn't been altered.

## Cloud credentials redaction

Cloud credentials redacted might have one of several redaction replacements. Some say `[REDACTED]`, while others might have more specific replacements such as `REDACTED_POSSIBLE_CLOUD_SECRET_ACCESS_KEY.`

Azure Databricks might redact certain long strings that appear randomly generated, even if they are not cloud credentials.

## Credentials in URI redaction

Azure Databricks detects `//username:password@mycompany.com` in URI and replaces `username:password` with `REDACTED_CREDENTIALS(hash_prefix)`. Azure Databricks computes the hash from `username:password` (including the `:`).

For example, Azure Databricks logs `2017/01/08: Accessing https://admin:admin@mycompany.com` as `2017/01/08: Accessing https://REDACTED_CREDENTIALS(d2abaa37)@mycompany.com`.
