---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/usage_tracking/02_Built_in_usage_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model usage - Built-in usage dashboard

[← Requirements + Query the usage table](<01_Requirements_Query_the_usage_table.md>) · [Usage table schema →](<03_Usage_table_schema.md>) · section 2/5 of [Track model usage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to monitor model usage for Unity Gateway services using the usage tracking system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/usage-tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Some workspaces do not yet show the **Govern** dropdown. In those workspaces, use the standalone **Create Dashboard**, **View Dashboard**, and **Update** buttons on the Unity Gateway page instead.

### Create built-in usage dashboard

Account admins can create a built-in Unity Gateway usage dashboard to monitor usage, track costs, and gain insights into model service performance and consumption. From the Unity Gateway page, click **Govern** in the top right, then click **Create Usage Dashboard**. The warehouse that runs the dashboard queries is selected automatically.

Note

Dashboard creation is restricted to account admins because it requires `SELECT` permissions on the `system.ai_gateway.usage` table. The dashboard's data is subject to the `usage` table's retention policies. See [Which system tables are available?](https://learn.microsoft.com/en-us/admin/system-tables/#tables).

When a newer version of the built-in usage dashboard is available, account admins can click **Update** on the dashboard version row in the **Govern** dropdown on the Unity Gateway page.

You can use the following dashboard configuration options to manage the dashboard:

- **Scope**: Select whether to scope the dashboard to the account or workspace.
- **Permissions**: Choose whether queries run using the dashboard owner’s permissions or each viewer’s permissions. See [What are shared data permissions?](<../../16_Business_intelligence/share/_index.md>).
- **Automatic updates**: When you enable this option, the dashboard updates automatically whenever a newer version becomes available and an account administrator visits the Unity Gateway page.

![ai-gateway update dashboard options](<../../_media/update_dashboard_options_be1529_4efe95.png>)

When the dashboard is updated to version `0.3` or higher, a schedule is automatically created to refresh the dashboard every 6 hours. If needed, this schedule can be disabled in the Lakeview dashboard. See [Create a schedule](<../../16_Business_intelligence/schedule_subscribe/_index.md>).

### View usage dashboard

To view the dashboard, click **Govern** in the top right of the Unity Gateway page, then click **Usage Dashboard**. The dashboard opens in a new tab. The built-in dashboard has comprehensive visibility into Unity Gateway model service usage, performance, and cost. It includes multiple pages tracking requests, token consumption, latency metrics, error rates, cost breakdowns, external MCP server traffic, and coding agent activity.

![ai-gateway usage dashboard](<../../_media/usage_dashboard_46431d_bc55eb.png>)

The dashboard provides cross-workspace analytics by default. All dashboard pages can be filtered by date range and workspace ID.

- **Overview tab**: Shows high-level usage metrics including daily request volume, token usage trends over time, top users by token consumption, and total unique user counts. Use this tab to get a quick snapshot of overall Unity Gateway activity and identify the most active users and models.
- **Performance tab**: Tracks key performance metrics including latency percentiles (P50, P90, P95, P99), time to first byte, error rates, and HTTP status code distributions. Use this tab to monitor model service health and identify performance bottlenecks or reliability issues.
- **Usage tab**: Shows detailed consumption breakdowns by model service, workspace, and requester. This tab shows token usage patterns, request distributions, and cache hit ratios.
- **Cost Observability tab**: Shows cost breakdowns by model service, target model, user, service tags, and request tags. This tab also includes estimated cost for external models. See [Analyze Unity Gateway cost](<../cost_observability/_index.md>).
- **External MCP Server tab**: Shows request volume, error rates, users and connections, and daily usage trends for external MCP server traffic.
- **Coding Agents tab**: Tracks activity from integrated coding agents including Claude Code, Codex CLI, Cursor, and Gemini CLI. This tab shows metrics like active days, coding sessions, commits, and lines of code added or removed to monitor developer tool usage. See [Coding agent dashboard](<../coding_agent_observability.md#usage-dashboard>) for more details.
