---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/migrate_to_context_based_ingress"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace IP access lists to context-based ingress

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Databricks Labs migrate-ip-acls CLI tool to migrate existing workspace IP access lists to a context-based ingress policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/migrate-to-context-based-ingress); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace IP access lists restrict access based on source IP addresses alone. Context-based ingress controls let account admins create allow and deny rules based on multiple conditions, including user identity, request type, and network source. This provides more granular control over who can reach your workspace and from where.

Databricks recommends using context-based ingress as the primary control for workspace ingress. For an overview of how context-based ingress evaluates requests, see [Context-based ingress control](<../context_based_ingress/_index.md>).

You can use the Databricks Labs [migrate-ip-acls CLI tool](https://github.com/databrickslabs/migrate-ip-acls) to migrate existing workspace IP access lists to a context-based ingress policy.

## Sections (read in order)

1. [Requirements + How the migration tool works](<01_Requirements_How_the_migration_too.md>)
2. [Use the migration tool](<02_Use_the_migration_tool.md>)
3. [Verify the migration](<03_Verify_the_migration.md>)
