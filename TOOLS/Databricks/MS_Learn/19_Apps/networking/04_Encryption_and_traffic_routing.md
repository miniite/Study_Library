---
id: "TOOLS/Databricks/MS_Learn/19_Apps/networking/04_Encryption_and_traffic_routing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure networking for Databricks Apps - Encryption and traffic routing

[← Deploy apps in Private Link environments](<03_Deploy_apps_in_Private_Link_enviro.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure networking for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This article explains how to configure networking for your re:\[app].
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps uses dedicated routing paths and multiple encryption layers to secure network communications and protect data.

### Traffic routing

Traffic between the Azure Databricks control plane, compute plane, other Azure Databricks resources, and cloud services travels over the cloud provider's global network and doesn't traverse the public internet.

Traffic between users and `databricksapps.com` (or `databricksapps.us` for AWS GovCloud, or `databricksapps.mil` for AWS GovCloud DoD) might traverse the public internet depending on the user's network location. To avoid public internet routing, configure front-end private connectivity.

### Encryption in transit

All network communications to and from apps are encrypted:

- **User traffic:** Communication between users and `databricksapps.com` (or `databricksapps.us` / `databricksapps.mil` for AWS GovCloud) uses Transport Layer Security (TLS) 1.3 encryption.
- **Control plane traffic:** Communication between the Azure Databricks control plane and compute plane uses mutual TLS (mTLS) for management operations including app creation, updates, and deletion.

### Encryption at rest

Databricks Apps encrypts stored data using the following methods:

- **Application code:** Azure Databricks stores app code in workspace files and uses the same encryption as notebooks and other workspace files.
- **Compute storage:** Apps use ephemeral host operating system disks encrypted with AES-256 and the cloud provider's default encryption implementation.
