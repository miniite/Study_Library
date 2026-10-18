---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/02_Connectivity_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Connectivity model

[← Why choose an inbound connection?](<01_Why_choose_an_inbound_connection.md>) · [Prerequisites →](<03_Prerequisites.md>) · section 2/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure private connectivity in one of two ways:

- **No public access**: This configuration disables all public access to the workspace. All user traffic must originate from a VNet connected through a private endpoint. This model is required for full traffic privatization. For full traffic privatization you also need a classic compute plane Private Link connection. See [Private Link concepts](<../privatelink_concepts/_index.md>).
- **Hybrid access**: Private Link is active, but public access remains enabled with context-based ingress controls and IP access lists. Context-based ingress controls let you restrict access based on identity, request type, and network source. This allow you to safely permit access from trusted public sources (for example, static corporate IPs), while still using Private Link for private connectivity.

This guide explains how to implement the hybrid access model. We achieve this using a standard hub-and-spoke network topology.

## Architecture overview

This model uses the transit VNet:

- Transit VNet: This is your central virtual network containing all the private endpoints needed for client access to workspaces and browser authentication. Your browser authentication workspace also connects to this VNet.


