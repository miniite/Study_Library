---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/concepts_44e824/06_Publishing_and_sharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard concepts - Publishing and sharing

[← Interactivity](<05_Interactivity.md>) · [Next steps →](<07_Next_steps.md>) · section 6/7 of [Dashboard concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about AI/BI dashboards, a data visualization platform for building interactive reports and sharing insights across your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts](https://learn.microsoft.com/en-us/azure/databricks/dashboards/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dashboards support two states: **draft** and **published**. Changes to a draft dashboard are saved automatically but are not visible to viewers until you publish.

### Publishing

When you publish a dashboard, you create a snapshot that viewers can access. The published version remains unchanged until you publish again, even if you continue editing the draft.

Publishing options:

- **Shared data permissions**: Viewers see data based on the publisher's permissions. This simplifies sharing with users who don't have direct access to the underlying data, but requires careful permission management.
- **Individual data permissions**: Viewers see data based on their own Unity Catalog permissions. This ensures data governance and row-level security are enforced.

### Sharing levels

| Sharing level | Description |
| --- | --- |
| [Workspace sharing](<../share/_index.md>) | Share with users and groups within the same workspace. Users must have workspace access to view the dashboard. |
| [Account-level sharing](<../share/_index.md>) | Share with users across all workspaces in your account. Users can view the dashboard even without workspace access, enabling broader collaboration. |

Additional sharing capabilities:

- **Embedding**: Embed published dashboards in external websites and applications using iframes
- **Schedules and subscriptions**: Set up automated refresh schedules and email or Slack notifications for stakeholders
- **Genie Agents**: Publish companion Genie Agents to enable natural language data exploration alongside your dashboards

For details, see [Share a dashboard](<../share/_index.md>) and [Manage scheduled dashboard updates and subscriptions](<../schedule_subscribe/_index.md>).

## Draft and published workflows

Understanding the relationship between draft and published dashboards is important for collaboration and maintenance:

- **Draft dashboards**: All edits happen in draft mode. Multiple users with edit permissions can collaborate on a draft. Changes are auto-saved but not visible to viewers.
- **Publishing**: When ready, click **Publish** to create or update the published version. You can optionally include a changelog message.
- **Viewer experience**: Viewers always see the last published version, not the current draft. This prevents work-in-progress changes from affecting stakeholders.
- **Discard changes**: If you want to revert your draft to match the last published version, use **Discard changes** from the dashboard menu.

## Performance and optimization

AI/BI dashboards are optimized for performance with several built-in features:

- **Client-side caching**: Datasets under 100MB and 100,000 rows are cached in the browser for faster visualization updates
- **Query optimization**: Dashboards automatically optimize queries to reduce compute usage and improve response times
- **Incremental loading**: Large datasets are loaded progressively to maintain responsiveness
- **Scheduled refresh**: Configure refresh schedules for published dashboards to pre-compute results

For details, see [Dataset optimization and caching](<../caching.md>).

## Governance and security

AI/BI dashboards integrate with Azure Databricks security and governance features:

| Security feature | Description |
| --- | --- |
| Unity Catalog integration | All data access is governed by Unity Catalog permissions, including row filters and column masks |
| [Permission levels](<../share/_index.md>) | Control who can view, edit, or manage dashboards using workspace and account-level permissions |
| [Audit logs](<../monitor_usage.md>) | Track dashboard access and modifications using audit logs and system tables |
| Tags | Organize and categorize dashboards using tags for governance and discovery |

For details, see [Monitor dashboard usage](<../monitor_usage.md>).

## Automation and integration

AI/BI dashboards support programmatic workflows for teams that need to automate dashboard management:

- **Import and export**: Transfer dashboards across workspaces by exporting and importing JSON files
- **Git integration**: Version control your dashboards using Git repos and sync changes across environments
- **Declarative Automation Bundles**: Manage dashboards as code using Declarative Automation Bundles for infrastructure-as-code workflows
- **REST APIs**: Automate dashboard creation, updates, and sharing using Azure Databricks REST APIs
- **Lakeflow Jobs**: Schedule dashboard updates and refreshes using Lakeflow Jobs

For details, see [Dashboard developer workflows](<../automate.md>).
