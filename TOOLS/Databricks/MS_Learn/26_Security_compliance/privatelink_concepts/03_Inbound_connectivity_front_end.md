---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts/03_Inbound_connectivity_front_end"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts - Inbound connectivity (front-end)

[← Choose the right Private Link implementation](<02_Choose_the_right_Private_Link_impl.md>) · [Outbound connectivity (serverless) →](<04_Outbound_connectivity_serverless.md>) · section 3/7 of [Private Link concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Inbound Private Link secures the connection from users to Azure Databricks workspaces and account-level resources. Traffic routes through a private endpoint in your transit VNet instead of public IPs. Inbound Private Link provides secure access to:

- Azure Databricks web application
- REST API
- Databricks Apps
- Databricks Connect API
- Azure Databricks performance-intensive services

See [Configure inbound private connectivity](<../front_end_private_connect/_index.md>).



**Inbound private connectivity to performance-intensive services**

### Inbound private connectivity to performance-intensive services

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Private Link for performance-intensive services provides private connectivity to the following services:

- Zerobus Ingest
- Lakebase Autoscaling

See [Configure inbound Private Link for performance-intensive services](<../service_direct_privatelink/_index.md>).

**Web authentication for browser-based SSO**

### Web authentication for browser-based SSO

When using Private Link for front-end access, a specialized `browser_authentication` endpoint is required to make Single Sign-On (SSO) work for web browser logins over a private connection. It securely handles the SSO authentication callbacks from Microsoft Entra ID that otherwise are blocked on a private network. This process doesn't affect REST API authentication.

- **Deployment rule**: Only one `browser_authentication` endpoint can exist per Azure region and private DNS zone. This single endpoint serves all workspaces in that region that share the same DNS configuration.
- **Production best practice**: To prevent outages, create a dedicated "private web auth workspace" in each production region. Its sole purpose is to host this critical endpoint. Disable "Public network access" for this workspace and verify no other front-end private endpoints are created for it. If this host workspace is deleted, web login fails for all other workspaces in the region.
- **Alternative configuration**: For simpler deployments, you can host the endpoint on an existing workspace instead of creating a dedicated one. This is suitable for non-production environments or if you're confident you only have one workspace in the region. However, be aware that deleting the host workspace immediately breaks authentication for any other workspaces that depend on it.
