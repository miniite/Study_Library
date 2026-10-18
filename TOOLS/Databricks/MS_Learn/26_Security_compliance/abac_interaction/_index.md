---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/abac_interaction"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use RBAC with ABAC

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Databricks RBAC interacts with attribute-based access control (ABAC) in Unity Catalog, including identity-function behavior and combined-use patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Role-based access control (RBAC) and [attribute-based access control (ABAC)](<../../27_Unity_Catalog/abac.md>) in Unity Catalog are complementary controls designed to work together. They answer different questions:

- **RBAC** controls *which identity* a user acts as for a session. A user assumes a role to act with that role's permissions instead of their own. Use RBAC to give one user several distinct permission sets they switch between explicitly — for example, separating access across clinical trials, projects, or sensitivity tiers.
- **ABAC** controls *what data* the active identity can see, row by row or column by column. Policies attach to data through [governed tags](<../../27_Unity_Catalog/governed_tags/_index.md>) and apply to whichever identity runs the query. Use ABAC for consistent filtering or masking across many tables driven by data attributes.

RBAC sets the active identity for the session, and ABAC evaluates its policies against that identity. This page covers how that interaction plays out in practice, the behavior of identity-related SQL functions, and combined-use patterns.

## Sections (read in order)

1. [How identity functions behave when assuming a role](<01_How_identity_functions_behave_when.md>)
2. [Common pitfall: row-level security views built on `current_user()`](<02_Common_pitfall_row_level_security.md>)
3. [Combined-use patterns](<03_Combined_use_patterns.md>)
