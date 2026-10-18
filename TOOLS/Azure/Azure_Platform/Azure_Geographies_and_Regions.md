---
id: "TOOLS/Azure/Azure_Platform/Azure_Geographies_and_Regions"
level: 4
type: "concept"
topic: "TOOLS/Azure/Azure_Platform"
tools: ["Azure"]
---

**L4 Advanced** · [↑ Azure Platform](<_index.md>)

# **Azure Geographies, Regions, Region Pairs, and Availability Zones**

Azure’s global infrastructure is designed to deliver high availability, resiliency, compliance, and low-latency cloud services. Understanding how geographies, regions, region pairs, and availability zones are structured helps organizations choose the correct deployment location for regulatory, performance, and business continuity needs.

---

# **1. Azure Geographies**

Azure geographies are large-defined areas of the world that contain multiple regions.
They exist to:

* Meet regional compliance, sovereignty, and legal requirements.
* Localize data residency.
* Ensure disaster recovery constraints within the same geopolitical boundary.

**Key points:**

* Azure currently maintains physical data centers in **140+ countries**.
* Each geography contains two or more regions that are isolated from other geographies.
* Ensures boundary-based compliance (e.g., Europe data stays in Europe, US data stays in the US).

You can explore all current Azure geographies in Microsoft’s documentation.

---

# **2. Azure Regions**

A region is a **set of datacenters deployed within a latency-defined perimeter**, connected through a dedicated, low-latency network.

**Characteristics:**

* Each region belongs to a specific Azure geography.
* Regions follow the data compliance and legal standards of that geography (e.g., GDPR for Europe).
* Not every service is available in every region.
* Many regions support availability zones (minimum of 3 zones if supported).

**Why regions matter:**

* Compliance with local laws and policies.
* Data residency requirements.
* Latency and performance optimization.
* Redundancy and disaster recovery planning.

Example:
"East US" and "West US" are two distinct Azure regions within the United States geography.

---

# **3. Azure Region Pairs**

Azure pairs almost every region with another region within the same geography.
Together, these two regions form a **region pair**.

**Purpose**:
Provide higher resiliency in case an entire region experiences a major outage (natural disaster, widespread power failure, etc.).

**Key characteristics:**

* Regions in a pair are at least **300 miles (approx.) apart** when feasible.
* Paired regions are within the **same geography** to maintain data residency and legal compliance.
* If one region goes down, Microsoft prioritizes restoring the paired region.
* Planned maintenance is rolled out to region pairs one at a time.
* Automatic failover occurs for many services supporting geo-replication (example: Azure Storage GRS).

**Example region pairs:**

* East US ↔ West US
* North Europe ↔ West Europe
* Southeast Asia ↔ East Asia

Region pairs are crucial for business continuity and disaster recovery (BCDR).

---

# **4. Azure Availability Zones**

An availability zone is a **physically separate location inside an Azure region**, designed to protect workloads from datacenter-level failures.

Each zone contains one or more datacenters with:

* Independent power
* Independent networking
* Independent cooling

These zones are connected through high-bandwidth, low-latency fiber networks.

**Key points:**

* Provide **99.99% VM uptime SLA** when VMs are deployed across zones.
* Not available in all Azure regions.
* Supported for major services such as:

  * Azure Virtual Machines
  * Azure App Services
  * Azure Kubernetes Service
  * SQL Managed Instance (zone redundant)
  * Many storage and database services depending on region

**Why use Availability Zones?**

* To protect from **datacenter-level outages**.
* To run mission-critical applications with high resilience.
* To ensure low latency across replicated resources within the same region.

---

# **5. Difference Between Availability Zones and Availability Sets**

**Availability Zones** protect from **datacenter-level failures**.
**Availability Sets** protect from **hardware-level failures within the same datacenter**.

More detailed comparison is given in the final table.

---

# **Summary Difference Table**

### **Azure Infrastructure Comparison**

| Feature                   | Azure Geographies                                    | Azure Regions                                   | Region Pairs                             | Availability Zones                              | Availability Sets                                  |
| ------------------------- | ---------------------------------------------------- | ----------------------------------------------- | ---------------------------------------- | ----------------------------------------------- | -------------------------------------------------- |
| **Definition**            | Large geopolitical areas containing multiple regions | A set of datacenters deployed within a boundary | Two regions paired within same geography | Physically separate datacenters inside a region | Logical grouping of VMs within a datacenter        |
| **Purpose**               | Data sovereignty, compliance                         | Localized deployment and compliance             | High resiliency and disaster recovery    | Protect against datacenter outages              | Protect against hardware/host failures             |
| **Physical Separation**   | Highest (multi-country/large area)                   | Medium (within a country/area)                  | 300+ miles when possible                 | High (separate datacenters)                     | Low (same datacenter)                              |
| **Compliance Focus**      | Very high                                            | High                                            | Medium                                   | Not compliance-driven                           | Not compliance-driven                              |
| **Used For**              | Ensuring national or regional data laws              | Choosing where to deploy workloads              | Cross-region disaster recovery           | High availability of mission-critical apps      | Ensuring VM redundancy across fault/update domains |
| **Automatic Failover**    | No                                                   | No                                              | Yes (service-dependent)                  | No                                              | No                                                 |
| **Fault Isolation Level** | Geography                                            | Region                                          | Region-level                             | Datacenter-level                                | Hardware rack-level                                |
| **Examples**              | Europe, US, India                                    | East US, West Europe                            | East US ↔ West US                        | Zone 1/2/3 in Central India                     | Fault Domain 1/2/3                                 |
| **Availability Impact**   | Indirect                                             | Regional performance                            | Increases DR reliability                 | 99.99% VM SLA                                   | 99.95% VM SLA                                      |

