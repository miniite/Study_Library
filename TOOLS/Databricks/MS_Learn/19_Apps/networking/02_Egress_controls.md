---
id: "TOOLS/Databricks/MS_Learn/19_Apps/networking/02_Egress_controls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure networking for Databricks Apps - Egress controls

[← Network architecture + Ingress controls](<01_Network_architecture_Ingress_contr.md>) · [Deploy apps in Private Link environments →](<03_Deploy_apps_in_Private_Link_enviro.md>) · section 2/4 of [Configure networking for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This article explains how to configure networking for your re:\[app].
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To control outbound traffic from your app, create a network connectivity configuration (NCC) and apply network policies to the workspace hosting the app.

### Network connectivity configurations

Use a [network connectivity configuration](<../../26_Security_compliance/serverless_network_security.md#ncc>) to securely connect your app to Azure services. NCCs provide stable subnet IDs that you can add to a storage account firewall to explicitly allow access from your app and other serverless compute.

To further restrict egress traffic to private destinations, configure serverless private endpoints for Azure resources or route traffic through an Azure load balancer in your VNet.

### Network policies

Use [network policies](<../../26_Security_compliance/manage_network_policies/_index.md>) to enforce egress restrictions on Databricks apps and other serverless workloads. This is useful when you need to meet organizational or compliance requirements for controlling outbound connectivity.

Note

Network policies are only available on the Premium tier.

Apply a network policy if your app:

- Must limit access to a specific set of approved external domains
- Needs to prevent accidental data exfiltration
- Must comply with security or compliance standards that restrict outbound internet traffic

#### Required egress domains for app deployment

When you use restricted egress network policies, you must allowlist specific domains for app builds or runtime to succeed. Without these domains, app deployments fail because the build process can't download dependencies or communicate with required services.

The following domains are required for all Databricks apps deployments:

| Domain | Purpose |
| --- | --- |
| `*.databricksapps.com` | App serving and user connectivity |
| `*.databricksapps.us` | App serving and user connectivity (AWS GovCloud only) |
| `*.databricksapps.mil` | App serving and user connectivity (AWS GovCloud DoD only) |
| `pypi.org`, `files.pythonhosted.org` | Python package downloads during app builds (required if your app uses `requirements.txt`) |
| `registry.npmjs.org` | Node.js package downloads during app builds (required if your app uses `package.json`) |

Additionally, Azure deployments might require these domains:

| Domain | Purpose |
| --- | --- |
| `*.blob.core.windows.net` | Azure Blob Storage endpoints used by apps that connect to Azure storage |
| `*.dfs.core.windows.net` | Azure Data Lake Storage endpoints used by apps that connect to ADLS |

Your app might require additional domains depending on your specific dependencies or the external APIs it calls. For example, if your app calls a third-party REST API, add that API's domain to the allowlist.

Important

In Private Link environments with restricted egress, missing domain allowlist entries commonly cause app deployment failures. If your app fails to deploy, check the `system.access.outbound_network` system table for denied connection attempts to identify which domains to add. See [Check denial logs](<../../26_Security_compliance/manage_network_policies/_index.md>).

#### Best practices for configuring network policies

Follow these guidelines to avoid unintended disruptions and ensure that your apps can access required resources:

- Allow only required destinations. Add fully qualified domain names (FQDNs) for public or private resources that your app needs. See [Required egress domains for app deployment](#required-egress-domains) for the minimum set of domains needed for deployment.
- Include package repositories as needed. If your app installs public Python or Node.js packages, you might need to allow domains such as `pypi.org` for Python, or `registry.npmjs.org` for Node. Your application might require additional or different domains depending on your specific dependencies. Without these repositories, app builds that rely on `requirements.txt` or `package.json` might fail.
- Use dry-run mode to validate your network policy. This mode simulates policy enforcement without blocking traffic.
- Review denied connection attempts using the `system.access.outbound_network` table. This helps you identify domains that you might need to allow. See [Check denial logs](<../../26_Security_compliance/manage_network_policies/_index.md>).

- Add any required external domains, such as trusted APIs or Azure storage accounts not registered in Unity Catalog.
