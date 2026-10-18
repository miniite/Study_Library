---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/07_Share_a_Genie_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - Share a Genie Agent

[← Configure settings](<06_Configure_settings.md>) · [More agent actions →](<08_More_agent_actions.md>) · section 7/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Genie Agents use two separate credentials. Compute access to the SQL warehouse uses the embedded credentials of the author who configured the warehouse, so end users do not need warehouse permissions. Data access is always evaluated as the end user's own Unity Catalog identity: users see only the data they are authorized to access, and each query is attributed to the end user in [query history](<../../09_Data_warehousing/query_history.md>) and the [agent's monitoring page](<../monitor/_index.md>). Any question about data a user cannot access generates an empty response. See [How data access works](<../concepts/_index.md>).

To restrict the data each user can see within the same Genie Agent, apply row-level security to the underlying tables in Unity Catalog. Row filters and column masks defined in Unity Catalog are enforced per user automatically, regardless of how the Genie Agent is shared. See [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).

When you share a Genie Agent, users must have the following permissions to interact with the agent:

- **Entitlements:** The consumer access or Databricks SQL workspace entitlement. See [Manage entitlements](<../../26_Security_compliance/entitlements.md>).
- **Compute:** Queries run using the compute credentials embedded by the author who configured the warehouse. End users do not need direct warehouse permissions.
- **Data access:** At least `SELECT` privileges on all of the Unity Catalog data objects used in the agent. Users only see data they have permission to access.
- **Genie Agent ACLs:** At least CAN VIEW/CAN RUN permissions on the Genie Agent. See [Genie Agent ACLs](<../../26_Security_compliance/access_control/05_Feature_tables_ACLs.md#genie-agent-acls>).

New Genie Agents are saved to your user folder by default. Like other workspace objects, they inherit permissions from their enclosing folder. You can use your workspace folder structure to share them with other users. See [Workspace browser](<../../05_Workspace_UI/workspace_browser.md>).

You can also specify certain users or groups (including all account users) to share with at a given permission level: CAN MANAGE, CAN EDIT, CAN RUN, and CAN VIEW.

To share with specific users or groups:

1. Click **Share**.
2. Enter the users or groups you want to share the agent with. Then, click **Add** and set appropriate permission levels. Individual users and members of small groups receive an email notification confirming that the agent has been shared.
3. Use the **Copy link** button at the bottom of the Share dialog to get a shareable link to the Genie Agent. Privileged users can click the link to open the Genie Agent in a new tab and ask questions.

To share with all account users:

1. Click **Share**.
2. Select **All account users**.
3. Set the appropriate permission level.

Agent users can also share individual conversations. See [Share a conversation](<../talk_to_genie/_index.md>).

To share a Genie Agent with users outside your organization using OpenSharing, see [Share a Genie Agent using OpenSharing](<../../10_Data_sharing/share_genie_agent.md>).
