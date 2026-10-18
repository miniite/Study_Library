---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor coding agent activity

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-observability)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor coding-agent activity, model usage, and traces in Unity Gateway with the usage dashboard, usage tracking, and the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-observability](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor your team's coding agents in Unity Gateway: coding-agent activity, model usage, and request traces. Start with the usage dashboard, then investigate individual requests and agent execution with tracing.

## Usage dashboard

Open **Unity Gateway > Govern > Usage Dashboard**. The **Coding Agents** tab shows activity such as active days, coding sessions, commits, and lines of code added or removed. Use the dashboard's usage, performance, and cost views to investigate consumption and spending.

![Coding agent dashboard](<../_media/coding_agent_dashboard_37d035_bfcaf1.png>)

If a dashboard has not been created, an account admin can create it from **Govern > Create Usage Dashboard**. See [Built-in usage dashboard](<usage_tracking/02_Built_in_usage_dashboard.md#built-in-usage-dashboard>).

## Usage tracking

Query `system.ai_gateway.usage` to analyze model requests by user, model, or workspace, including token usage, latency, and errors. See [Track model usage](<usage_tracking/_index.md>) for access requirements and the table schema.

## Tracing

Important

The unified trace table is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). An account admin must enable the **Enhanced Unity Gateway** preview from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

The unified trace table stores gateway request traces and client-side agent traces in the same Unity Catalog table:

- **Gateway traces** capture model and MCP requests handled by Unity Gateway. Collection starts when you enable unified tracing.
- **Client-side traces** capture activity emitted by the coding agent on the developer's machine. Enable them through the Unity Gateway CLI to add agent execution details to the same table.

### Set up unified tracing

With the **Enhanced Unity Gateway** preview enabled, a metastore admin creates the trace table once for workspaces attached to the metastore:

1. Open **Unity Gateway > Govern > Traces** and click **Set up tracing**.
2. Select the catalog and schema for the trace table.
3. Click **Save**.

Traces are stored at the Unity Catalog location selected during setup: `<catalog>.<schema>.<table>`. Open **Govern > Traces** to inspect them, or query the table in Databricks SQL. The table owner must grant access before other users can query it.



For access controls and query examples, see [Monitor all AI activity using the unified trace table](<unified_trace_table/_index.md>). For columns and span attributes, see the [Unified trace table schema reference](<unified_trace_table_reference.md>).

During Beta, the unified trace table has some limitations. See [Limitations](<unified_trace_table/08_Limitations.md#limitations>).

### Enable client-side tracing

The Unity Gateway CLI configures Claude Code and Codex to send their traces to the unified trace table you set up above.

In your [coding agent configuration](<coding_agent_configure_govern.md#publish-a-configuration>), add the following setting inside each supported agent's existing `config` object, then publish the update:

```json
{
  "tracing": {
    "enabled": true
  }
}
```

Developers launch the agent through `ug claude` or `ug codex`. The CLI applies the tracing setting and configures the export endpoint and authentication. To apply an update immediately, see [Sync configuration updates](<coding_agent_configure_govern.md#apply-the-configuration>).

To send client-side traces from your own applications to the unified trace table, see [Send client-side traces from your application](<unified_trace_table/_index.md>).

## Next steps

- [Configure coding agents centrally](<coding_agent_configure_govern.md>)
- [Manage budgets](<budgets.md>)
