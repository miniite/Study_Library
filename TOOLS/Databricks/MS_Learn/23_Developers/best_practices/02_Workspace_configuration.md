---
id: "TOOLS/Databricks/MS_Learn/23_Developers/best_practices/02_Workspace_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Developer best practices on Databricks - Workspace configuration

[← Source control](<01_Source_control.md>) · [CI/CD recommendations →](<03_CI_CD_recommendations.md>) · section 2/6 of [Developer best practices on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about development and CI/CD best practices and workflows recommended by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices](https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Isolate workspace environments

Isolate workspace environments to minimize the impact of a failed deployment. For example:

- **Small teams (up to 5 data engineers)**: Start with two workspaces (development and production) in a single cloud account.
- **Growing teams (5+ data engineers)**: Move to three workspaces (development, staging, and production). Staging should be functionally representative of production — same bundle configuration, schema, and critical integrations — even if it is scaled down.
- **Regulated industries** (banking, healthcare, defense): Physically isolate workspaces and cloud accounts to prevent data leakage. Managing isolation through IAM and Unity Catalog boundaries within a single account is possible but provides a less robust security posture.

For production workspaces, use serverless compute with network policies where possible. Otherwise, configure cloud accounts to use private subnets or VNets with tightly controlled egress and network security controls.

For more information, see [Context-based network policies](<../../26_Security_compliance/context_based_policies.md>).

### Isolate data storage

- Use a single Unity Catalog metastore and create separate catalogs for dev, staging (if applicable), and production, mirroring your workspace layout.
- Use personal schemas for individual developers for development and staging (non-production) catalogs.
- Bind the production catalog in `ISOLATED` mode to the production workspace only. Setting a catalog's isolation mode to `ISOLATED` ensures that production data is unreachable from development or staging environments, even if an identity is misconfigured.
- Reserve separate metastores, accounts, or regions only for organizations with regulatory, data-sovereignty, or multi-region requirements that catalog-level isolation cannot satisfy.

### Treat table and column metadata as code

Treat table and column comments as part of your code. Keep them in `.sql` files alongside your Declarative Automation Bundles definitions, and deploy them through a metadata job so that accurate, business-facing definitions are always available. Write comments that describe what a row represents, the units, and valid values in plain language rather than repeating the column name.

### Configure personal schemas

During development, configure bundles to use a personal schema per user, for example `dev_${user_name}`. This prevents developers from overwriting each other's tables in a shared workspace.

### Use serverless compute

Use serverless compute to simplify cluster management and optimize cost. See [Connect to serverless compute](<../../18_Compute/serverless.md>).
