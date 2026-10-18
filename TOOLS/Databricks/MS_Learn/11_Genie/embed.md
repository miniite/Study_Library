---
id: "TOOLS/Databricks/MS_Learn/11_Genie/embed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Embed a Genie Agent in an external app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/embed)

<!-- explainer:start -->
> **From Microsoft Learn** - Embed a Genie Agent as an iframe in an external website or application so business users can query their data without navigating to Azure Databricks. Workspace admins configure allowed embedding surfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/embed](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Embed a Genie Agent as an iframe in an external website or application so users can interact with Genie inside your internal tools or portals without navigating to Azure Databricks. Workspace admins configure allowed embedding surfaces; embedded users can send prompts but cannot edit the agent configuration.

Note

Genie Agents were formerly known as Genie Spaces.

## Requirements

Before you can embed a Genie Agent, the following must be in place:

- **Workspace admin**: Must configure allowed embedding surfaces in Genie access management settings.
- **Agent author**: Must have at least CAN MANAGE permission on the Genie Agent.
- **End users**: Must have explicit access to the Genie Agent and the underlying data assets it uses. Users who are not signed in to Azure Databricks are prompted to authenticate before they can interact with the embedded agent.

Note

Embedded Genie Agent users can send prompts but cannot edit the agent configuration.

## Step 1: Configure allowed embedding surfaces

A workspace admin must configure allowed embedding surfaces before a Genie Agent can be embedded. See [Manage dashboard and Genie Agent embedding](<../16_Business_intelligence/embed.md>).

## Step 2: Generate the iframe code

After an admin has configured allowed surfaces, agent authors can generate the iframe embed code.

1. Open the Genie Agent you want to embed.
2. Click **Share**.
3. In the Share dialog, click **Embed space**.
4. Copy the generated iframe code.

## Step 3: Add the iframe to your application

Paste the iframe code into your external website or application.

To enable full functionality, including copying CSV data and copying conversation links, add the `allow="clipboard-write"` attribute to the iframe element:

```html
<iframe src="<your-genie-space-url>" allow="clipboard-write" width="100%" height="600"></iframe>
```

## Best practices

- **Grant explicit data access**: Make sure end users have access to both the Genie Agent and all underlying data assets used by the agent. Users only see data they have permission to access.
- **Enable clipboard access**: Include `allow="clipboard-write"` on the iframe element so users can copy query results and conversation links.
- **Limit allowed surfaces**: Only add domains to the allowed embedding surfaces list that you trust and control.
