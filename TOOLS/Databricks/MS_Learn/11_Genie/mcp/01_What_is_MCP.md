---
id: "TOOLS/Databricks/MS_Learn/11_Genie/mcp/01_What_is_MCP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Genie Code to MCP servers - What is MCP?

[← overview](<_index.md>) · [Use native connectors for third-party data sources →](<02_Use_native_connectors_for_third_pa.md>) · section 1/3 of [Connect Genie Code to MCP servers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Connect Genie Code to MCP servers and native connectors for Google Workspace, Microsoft 365, Atlassian, Glean, Slack, and GitHub.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp](https://learn.microsoft.com/en-us/azure/databricks/genie-code/mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[MCP](https://modelcontextprotocol.io/introduction) is an open source standard that connects agents to tools, resources, prompts, and other contextual information. MCP provides a standardized way to expose tools, data, and workflows to Genie Code without embedding that context directly into prompts or instructions.

MCP is designed for cases where important context already exists but is difficult to access from an agent, like Genie Code. MCP offers a secure way to give Genie Code access to context like the following:

- **Documentation systems**: Teams often keep runbooks or operational docs in tools like Confluence. Instead of copying sections into prompts, that content can be exposed once through an external MCP server and referenced when relevant. Your documents might also already be in Databricks as an AI Search index, which Genie Code can use to query relevant documents.
- **Tools and services**: Platform teams might maintain APIs or scripts for setup, validation, or deployment. MCP makes those capabilities directly available to Genie Code.
- **Data sources**: If you already have data in Databricks, you can connect Genie Code to a Genie Agent to help you analyze the data using natural language. For data stored outside Databricks, you can give Genie Code secure access through external MCP servers.
- **Custom apps**: You can also add custom functionality hosted through Databricks Apps. This allows you to connect Genie Code to proprietary tools, workflows, or integrations built specifically for you or your organization, all managed securely within your Databricks workspace.

In these cases, MCP replaces manual copy-pasting with a structured, reusable approach, making the right context available only when it is needed.

You can connect Genie Code to any MCP servers in your workspace that you have permission to use. Workspace administrators control which servers are available, while users can select from those approved sources as needed.

To learn more about MCP servers in Databricks and how to create your own, see [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).
