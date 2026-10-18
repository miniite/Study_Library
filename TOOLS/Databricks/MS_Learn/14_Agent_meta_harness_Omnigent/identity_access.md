---
id: "TOOLS/Databricks/MS_Learn/14_Agent_meta_harness_Omnigent/identity_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/14_Agent_meta_harness_Omnigent"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/omnigent/identity-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Omnigent identity and access

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/omnigent/identity-access)

<!-- explainer:start -->
> **From Microsoft Learn** - On Databricks, Omnigent uses your Databricks workspace identity for sign-in and governs session access with Read and Edit permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/omnigent/identity-access](https://learn.microsoft.com/en-us/azure/databricks/omnigent/identity-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Omnigent is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). For the open-source documentation, see the [Omnigent documentation](https://omnigent.ai/).

On Azure Databricks, Omnigent uses your Azure Databricks workspace identity. There's no separate Omnigent login, account, or password to manage. Authentication and single sign-on use your Azure Databricks login, and access is governed by Azure Databricks.

## Sign-in

When you open Omnigent from your Azure Databricks workspace, you're authenticated as your workspace user automatically. Every request carries your Azure Databricks identity, and Omnigent attributes your sessions and actions to that identity.

When you register your own machine as an Omnigent [host](https://omnigent.ai/docs/deploy/overview#runner) with the CLI, you authenticate to the workspace the same way:

```bash
omni login <workspace-url>
```

This signs in with your Azure Databricks identity so the host you register belongs to you. To register a host, see the [Omnigent quickstart](<quickstart.md>).

## Access control

Access to Omnigent and to individual sessions is governed by Azure Databricks:

- **Who can use Omnigent.** A workspace admin enables the Omnigent preview for your workspace. Anyone with workspace access and the preview enabled can use it.
- **Session visibility.** Each session is private to its owner until shared. Workspace admins do not have blanket access to every session; a session is visible to others only after the owner shares it.
- **Identity resolution.** Owners, collaborators, and the author of each turn are shown by their workspace email.

## Session permissions

When you share a session, you grant one of the following permission levels:

Warning

Grant **Edit** carefully. An editor can run shell commands and modify files on the host through the agent, including any action available through the Omnigent MCP server. An editor can also view your other session chats.

| Permission | What it allows |
| --- | --- |
| Read | View and follow along with the session in real time, similar to a viewer on a shared document. A reader cannot send messages or make changes. |
| Edit | Full control of the session: send messages, open shells, edit files in the host file system, and rename the session. |

## Mobile network access

The Omnigent mobile app connects to the same workspace host as the browser UI, so your workspace's existing front-end network controls apply to it unchanged. If your workspace uses an [IP access list](<../26_Security_compliance/ip_access_list_workspace.md>), mobile devices must connect from an allowed IP address, or the workspace rejects the request. Because mobile networks assign IP addresses dynamically, admins typically meet this requirement by routing mobile traffic through a corporate VPN whose egress IP addresses are in the workspace allow-list.

For the full set of front-end network controls, including IP access lists, Private Link, and context-based ingress, see [Users to Azure Databricks networking](<../26_Security_compliance/front_end.md>).
