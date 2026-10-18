---
id: "Certifications/Azure_Certification/AZ_900/Source_Validation/Gap_Fill_Addendum"
level: 4
type: "topic"
tools: ["Azure"]
---

# Gap-fill addendum

[↑ Source validation](<_index.md>)

> Topics that the source question banks test but the [Master Study Guide](<../Master_Study_Guide/AZ900_Master_Study_Guide.md>) does not cover. Written in my own words from general Azure knowledge and the Microsoft Learn material the other notes follow. **Check prices, response times and product names against Microsoft Learn before the exam.** They change.

## 1. Azure support plans (biggest gap)

The master has no section on support plans at all, yet about 19 source questions test them.

| Plan | Cost | Who it is for | Technical support cases | Notes |
|---|---|---|---|---|
| **Basic** | Included with every subscription | Everyone | **No.** Billing and subscription support only, 24x7 | Documentation, Microsoft Learn, community forums, Azure Advisor, Service Health |
| **Developer** | Low monthly fee | Trial and non-production | Yes, by **email**, business hours | Slowest response; no phone |
| **Standard** | Mid-tier monthly fee | Production workloads | Yes, **24x7 by phone and email** | Fastest case response is 1 hour for critical (Severity A) |
| **Professional Direct** | Highest self-service tier | Business-critical workloads | Yes, 24x7 | Adds **architecture guidance and reviews**, a named contact/delivery manager, faster routing |
| **Premier / Unified** (Enterprise) | Contract | Large enterprises | Yes | Adds a **Technical Account Manager (TAM)**; Premier is the older name |

Exam rules of thumb:

- **Cannot open a technical support request:** Basic only. Every paid plan can.
- **Cheapest plan with 24x7 phone access:** Standard.
- **Cheapest plan that includes an architectural review:** Professional Direct.
- Support requests are opened from the **Azure portal** (Help + support), not from support.microsoft.com.
- The **Knowledge Center** is a self-help documentation source, not a way to open a case.

## 2. Azure Activity Log

- Subscription-level log of **control-plane operations**: who did what, when (for example "user X stopped VM1").
- Kept for **90 days** by default; send it to Log Analytics or storage for longer.
- Answer to "which user turned off this VM / deleted this resource?" Not Azure Monitor metrics, not Access control (IAM), not Service Health.
- It is a data source inside **Azure Monitor**.

## 3. Azure Bastion

- PaaS service for **RDP and SSH to VMs over TLS from the Azure portal**, with **no public IP** on the VM and no jump box.
- Deployed into a virtual network (dedicated `AzureBastionSubnet`).
- Not the same as JIT VM access (a Defender for Cloud feature that opens NSG ports for a limited time).

## 4. VPN Gateway and the local network gateway

For a **site-to-site VPN** you create several Azure resources:

1. **Virtual network gateway (VPN gateway)** on the Azure side, in a `GatewaySubnet`.
2. **Local network gateway**: the Azure object that **represents your on-premises VPN device**. It holds the device's public IP and the on-premises address ranges.
3. A **connection** resource linking the two.

Exam question pattern: "defines the on-premises VPN appliance in Azure" → **local network gateway**.

## 5. Azure Network Watcher

Diagnostics for IaaS networking: IP flow verify (does an NSG allow this packet?), next hop, connection troubleshoot, topology, packet capture.

## 6. Microsoft Sentinel

Cloud-native **SIEM and SOAR**. It collects and analyses security events (including Azure AD sign-in logs). Older sources call it **Azure Sentinel**. It is not Defender for Cloud (posture and threat protection) and not Azure Monitor.

## 7. Smaller services that appear in the question banks

| Service | One-line definition |
|---|---|
| **Azure Automation** | Runbooks and scheduled process automation; update management for VMs |
| **Azure Data Factory** | Cloud ETL / data-integration pipelines |
| **Azure Data Lake Storage** | Storage built for big-data analytics (hierarchical namespace on Blob storage) |
| **Azure Analysis Services** | Managed semantic models for BI (feeds Power BI) |
| **Azure Lighthouse** | Cross-tenant management for service providers |
| **Azure AD Connect Health** | Monitors on-premises identity infrastructure (sync, AD FS) |
| **Azure AD Application Proxy** | Publishes on-premises web apps to external users through Azure AD |
| **Azure Event Hubs** | Big-data event ingestion; do not confuse with Event Grid or IoT Hub |
| **Azure Database for PostgreSQL (Hyperscale / Citus)** | Managed PostgreSQL with scale-out |

## 8. Lifecycle, preview and legal documents

- **Modern Lifecycle Policy:** Microsoft gives at least **12 months' notice** before it ends support for a service that has no successor.
- **Private preview:** invitation only. **Public preview:** any customer can try it, supplemental terms apply, **no SLA**, and it is not recommended for production. **General availability:** SLA applies.
- **Microsoft 365 product roadmap** is where feature lifecycle for Microsoft 365 (not Azure) is published.
- **Privacy Statement** says what personal data Microsoft processes and why. **Online Services Terms / Data Protection Addendum** are the contractual commitments. **Trust Center** and **Service Trust Portal** hold compliance reports; **Compliance Manager** (in the Service Trust Portal / Purview) tracks your own compliance score.

## 9. Renamed products (dumps use the old names)

| Old name in the dumps | Current name |
|---|---|
| Azure Active Directory (Azure AD) | Microsoft Entra ID |
| Azure AD Premium P1/P2 | Microsoft Entra ID P1/P2 |
| Azure Security Center | Microsoft Defender for Cloud |
| Azure Sentinel | Microsoft Sentinel |
| Azure Advanced Threat Protection / Azure ATP | Microsoft Defender for Identity |
| Windows Virtual Desktop | Azure Virtual Desktop |
| Azure SQL Data Warehouse | Azure Synapse Analytics (dedicated SQL pool) |
| Azure Machine Learning Studio (classic) | Azure Machine Learning (designer) |
| Azure Germany | Retired; Microsoft's Germany regions replaced it |
| Azure Cosmos DB (spelled "CosmosDB") | Azure Cosmos DB |

## 10. Source answers that are outdated or disputed

Found while comparing the question banks with the master. The first four I am confident about; the rest are judgement calls.

| Source question topic | Source says | Problem |
|---|---|---|
| What is required to use Azure Cost Management? | Enterprise Agreement | Outdated. Cost Management is available on EA, Microsoft Customer Agreement, pay-as-you-go and CSP |
| Azure Germany can be used by | "any user or enterprise that…" style answer | Azure Germany is retired for new customers |
| Evaluate regulatory compliance of the Azure environment | Two different answers across sources (Compliance Manager vs Security Center / Defender for Cloud) | Both exist. Read the options: **Defender for Cloud** gives the regulatory-compliance dashboard for your resources; **Compliance Manager** assesses Microsoft's and your controls |
| Activity Log lookback | 14 days in some question text | Retention is 90 days |
| Machine Learning "Studio" vs "designer" | Two versions of the same question | Same answer (Azure Machine Learning); name differs by era |
| Hotspot / drag-and-drop with no text answer | Answer only in an image | Not validated; see the report |

## 11. Quick check questions

Answers are below each question, collapsed.

**Q1.** Which Azure support plans let you open a technical support case?

<details><summary>Show answer</summary>Developer, Standard, Professional Direct and Premier/Unified. Not Basic.</details>

**Q2.** You need to record which administrator stopped a VM yesterday. What do you use?

<details><summary>Show answer</summary>The Activity Log.</details>

**Q3.** Which resource represents your on-premises VPN device in Azure?

<details><summary>Show answer</summary>A local network gateway.</details>

**Q4.** You want RDP to a VM with no public IP, from the portal. What do you deploy?

<details><summary>Show answer</summary>Azure Bastion.</details>

**Q5.** How much notice does Microsoft give before ending support for a service that has no successor?

<details><summary>Show answer</summary>At least 12 months.</details>

**Q6.** A web app SLA is 99.95% and its database SLA is 99.99%. What is the composite SLA?

<details><summary>Show answer</summary>About 99.94% (0.9995 × 0.9999).</details>
