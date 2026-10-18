---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/01_Why_choose_an_inbound_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Why choose an inbound connection?

[← overview](<_index.md>) · [Connectivity model →](<02_Connectivity_model.md>) · section 1/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Whether you use serverless or classic compute, users must connect to Azure Databricks. Organizations choose to connect to Azure Databricks for several reasons, including the following:

- Enhanced security: By restricting all access to private endpoints and disabling public access, you minimize the attack surface and verify all user interactions with Azure Databricks occur over a secure, private network.
- Compliance requirements: Many organizations have strict compliance mandates that require all data and management plane traffic to remain in their private network boundaries, even for SaaS services like Azure Databricks.
- Simplified network architecture (for specific use cases): If you are only using serverless compute, or your primary interaction with Azure Databricks is through the web UI or REST APIs, and you have no immediate need for private connectivity to data sources *from* Azure Databricks (which requires a classic compute plane Private Link connection), an inbound-only setup simplifies the overall network design.
- Data exfiltration prevention: By preventing public access and forcing all traffic through private endpoints, you reduce the risk of data exfiltration, ensuring traffic can only be accessed from authenticated network environments.
