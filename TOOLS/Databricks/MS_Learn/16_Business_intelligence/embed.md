---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/embed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/embed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dashboard and Genie Agent embedding

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/embed)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how workspace admins can manage embedding options for AI/BI dashboards and Genie Agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/embed](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/embed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows how workspace admins can manage embedding options for AI/BI dashboards and Genie Agents.

## What types of embedding can you do?

You can securely embed dashboards and Genie Agents in external websites and applications.

### Dashboard embedding

You can embed dashboards in the following ways:

- **Databricks-basic embedding:** Dashboard authors can generate iframe embed code using the **Share** dialog. Workspace admins can manage which domains, if any, are approved for hosting an embedded dashboard. Dashboard embedding requires users to have third-party cookies enabled. Workspace admins must enable embedding in the workspace and define the list of eligible domains. See [Basic dashboard embedding](<basic/_index.md>).
- **Embedding for external users:** (Public Preview) You can configure an external application to authenticate to Azure Databricks with a service principal and access a dashboard. Users who are able to access your external application can access the dashboard. Optionally, you can filter the data presented in the dashboard based on the user who is accessing it. Workspace admins must configure the external application to use the service principal and OAuth tokens required for authentication. See [What is embedding for external users?](<external_embed/_index.md>).

To learn more about available dashboard embedding options, see [Embed a dashboard](<embedding.md>).

### Genie Agent embedding

- **Genie Agent iframe embedding:** Genie Agent authors can generate iframe embed code from the **Share** dialog. Users who have access to the embedding application can send prompts and view results without editing the space configuration. Workspace admins must define the allowed surfaces for embedding before authors can share a Genie Agent this way. See [Embed a Genie Agent in an external app](<../11_Genie/embed.md>) and [Control allowed embed destinations](#allow-embed).

## Control allowed embed destinations

Embedding a dashboard or Genie Agent requires that the external website be explicitly allowed. To add allowed embed destinations to your workspace:

![Workspace admin settings are open to the Embed Dashboards heading.](<../_media/enable_embed_workspace_06885c_59423c.png>)

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Click **Security**.
3. Scroll down to the **External access** section.
4. In the **Embed dashboards** section, use the drop-down menu to set the embedding policy for your workspace. This setting applies to both dashboards and Genie Agents.

   There are three policy options:

   - **Allow**: Dashboards and Genie Agents can be embedded in any domain.
   - **Allow approved domains**: Dashboards and Genie Agents can only be embedded in sites that match the approved list.
   - **Deny**: Dashboards and Genie Agents cannot be embedded in any domain.

If you select **Allow approved domains**, use the following instructions to manage your list of approved domains:

1. Click **Manage** next to **Embed Dashboards**.
2. Type a domain in the **Approved domain** dialog's text field. Click **Add domain** after each entry.
3. Click **Save**.

Note

To embed your dashboard or Genie Agent in a Google Site, you must allow multiple domains owned and used by Google in addition to the address associated with your particular site. The required sites are:

- `sites.google.com`
- `www.gstatic.com`
- `*.googleusercontent.com`

### Tips for defining approved domains and routes

To specify allowed hosts, use the grammar defined in [W3C's Content Security Policy documentation](https://w3c.github.io/webappsec-csp/#grammardef-host-source). The examples in this section illustrate some common patterns.

### Allow subdomains

To allow all subdomains for a given domain, use a wildcard symbol (`*`) before the domain name. The following examples use `*.databricks.com` as a sample domain.

- **Matches:** Any subdomain
  - `some.databricks.com`
  - `app.databricks.com`
  - `anything.databricks.com`
- **Does not match:** Anything that has a different domain.
  - `another-databricks.com`
  - `app-databricks.com`

## Next steps

- **Set up basic embedding**: Configure embedding for users with Databricks accounts who can sign in directly to view dashboards. See [Basic dashboard embedding](<basic/_index.md>).
- **Configure embedding for external users**: Set up embedding for external users to allow users without Databricks accounts to access dashboards through service principal authentication. See [What is embedding for external users?](<external_embed/_index.md>).
- **Embed a Genie Agent**: Learn how space authors can generate iframe embed code and add it to an external application. See [Embed a Genie Agent in an external app](<../11_Genie/embed.md>).
- **Create and publish dashboards**: Learn how to create, configure, and publish AI/BI dashboards for embedding. See [Dashboards](<dashboards.md>).
- **Manage workspace security settings**: Configure additional security settings and access controls for your workspace. See [Manage your workspace](<../25_Administration/workspace_settings.md>).
