---
id: "TOOLS/Databricks/MS_Learn/19_Apps/networking/01_Network_architecture_Ingress_contr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure networking for Databricks Apps - Network architecture + Ingress controls

[← overview](<_index.md>) · [Egress controls →](<02_Egress_controls.md>) · section 1/4 of [Configure networking for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - This article explains how to configure networking for your re:\[app].
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Network architecture

Azure Databricks deploys apps on the serverless compute plane, where they receive traffic directly. This is similar to other route-optimized services like Model Serving and AI Search.

The connection process operates as follows:

1. Initial user requests to an Azure Databricks app initiate OAuth authentication with the control plane to validate the session and authorize access to the app.
2. Upon successful authentication, all subsequent requests are routed directly to the serverless compute plane without traversing the control plane.

Network security policies configured for the serverless compute plane apply to Databricks Apps traffic. This includes IP access lists and front-end private connectivity configurations.

Use the following features to limit access to your Azure Databricks workspace and apps from the public internet.

- **IP access lists:** Restrict workspace and app access to known and trusted IP ranges by enabling IP access lists at the workspace level. Only traffic from the configured IP ranges is allowed. For details, see [Configure IP access lists for workspaces](<../../26_Security_compliance/ip_access_list_workspace.md>).

- **Front-end private connectivity:** Route ingress traffic through an Azure Private Link connection to securely access apps over your VNet.

  You must configure conditional DNS forwarding for the `databricksapps.com` domain to ensure proper name resolution through your private connection. Otherwise, DNS queries for your app's domain might resolve to public IP addresses instead of the private endpoint. For setup instructions, see [Configure inbound Private Link for workspaces](<../../26_Security_compliance/front_end_private_connect/_index.md>).

  Legacy regional URLs aren't supported with Databricks Apps because they don't support OAuth, which is required for app authentication. For details, see [Legacy regional URL](<../../05_Workspace_UI/workspace_details.md#legacy-url>).
