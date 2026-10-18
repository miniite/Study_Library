---
id: "TOOLS/Databricks/MS_Learn/23_Developers/best_practices/04_Bundle_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Developer best practices on Databricks - Bundle management

[← CI/CD recommendations](<03_CI_CD_recommendations.md>) · [General development →](<05_General_development.md>) · section 4/6 of [Developer best practices on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about development and CI/CD best practices and workflows recommended by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices](https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create small bundles

Databricks recommends developing small, focused bundles over a single large bundle.

- Put everything that a single team owns into one bundle.
- Test and deploy through the same CI/CD pipeline that shares the same lifecycle and release cadence.
- Each bundle should cover all environments for a given project (dev, staging, production) rather than using separate bundles per environment.

Create separate bundles for:

- Different products or domains, for example "Billing analytics" and "Fraud detection"
- Different ownership or permission boundaries
- Workloads with clearly different lifecycles
- Cases where you need independent promotion or rollback

### Use sync.paths to synchronize shared folders

When managing multiple bundles in one repository, use `sync.paths` to synchronize shared folders from outside the bundle root. This allows different projects to share a common library folder, such as `../common`, while maintaining separate deployment identities.

### Deploy bundles to a dedicated location

Deploy bundles to a workspace location that you or your team owns, rather than `/Workspace/Shared`, which grants all workspace users access. A dedicated location lets you apply least-privilege permissions: grant `CAN_MANAGE` only to the people or team who own the bundle's resources. To move an existing deployment off `/Workspace/Shared`, see [How do I move a bundle deployment off /Workspace/Shared?](<../faqs_205a93.md#move-off-shared>).

### Model inter-bundle dependencies in CI/CD

When Bundle B depends on assets published by Bundle A, model that dependency in your CI/CD or orchestration layer rather than collapsing both into one bundle.

- Make Bundle A's deploy-and-publish workflow an explicit prerequisite for Bundle B. Wire your pipeline so Bundle B starts only after Bundle A's deployment succeeds and all required validation checks pass.
- Pass published asset identifiers or locations forward as pipeline inputs, and fail fast if upstream assets are missing. This ensures Bundle B never deploys against a partially published state.

For more information about bundle sharing, see [Sharing bundles and bundle files](<../sharing.md>).

### Custom bundle templates

Use custom Declarative Automation Bundles templates as the default starting point for new projects so that every project inherits the same guardrails - permissions, tagging, cluster policies, CI/CD wiring, and instance baselines — without each team solving from scratch.

Templates should encode shared, long-lived conventions such as governance, performance defaults, environment layout, and quota limits. Avoid app-specific business logic, secrets, or one-off configuration in templates.

Parameterize only inputs that are expected to vary by team, project, or environment:

- Project or application name
- Target workspace settings
- Catalog or schema names
- Service principal identifiers
- Schedules and notification settings

Keep platform guardrails and shared defaults fixed in the template rather than parameterizing them.

For information about custom bundle templates and how to create them, see [Declarative Automation Bundles project templates](<../templates/_index.md>).

### Plan for rollbacks and hotfixes

Keep bundles small enough that you can do a targeted rollback on a single bundle rather than coordinating a rollback across many unrelated workloads.

During an incident:

1. Revert or roll back the affected bundle to the last known good version.
2. Use a hotfix only for urgent, narrowly scoped fixes that cannot wait for the normal promotion flow.
3. Merge any hotfix back to the main branch immediately after validation so the trunk remains the single source of truth.
