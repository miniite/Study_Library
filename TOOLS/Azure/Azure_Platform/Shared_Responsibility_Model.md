---
id: "TOOLS/Azure/Azure_Platform/Shared_Responsibility_Model"
level: 4
type: "concept"
topic: "TOOLS/Azure/Azure_Platform"
tools: ["Azure"]
---

**L4 Advanced** · [↑ Azure Platform](<_index.md>)

# **Shared Responsibility Model – Microsoft Azure**

Azure follows the general cloud shared responsibility principles, but with Azure-specific clarity on **what Microsoft manages** and **what the customer manages**. Azure’s version is often called the **Cloud-Enabled Shared Responsibility Model**.

This model helps organizations understand exactly how responsibilities shift when workloads are deployed using Azure’s **IaaS, PaaS, or SaaS** services.

---

## **Purpose of Azure’s Shared Responsibility Model**

Azure’s model helps organizations:

* Choose the right Azure services (IaaS/PaaS/SaaS)
* Understand what **security tasks Azure handles**
* Understand what **security tasks customers must handle**
* Architect applications responsibly
* Maintain compliance across geographies
* Identify gaps early

Because Azure operates in **140+ countries** and must comply with different **regional policies and regulations**, this model ensures both Azure and the customer protect their shared environment properly.

---

# **What Azure is Responsible For (Security *of* the Cloud)**

Microsoft Azure handles securing the **infrastructure that runs Azure services**, including:

### **1. Physical Datacenters**

* Physical security
* Access control
* Power, cooling, hardware lifecycle
* Environmental protection (fire, flood, disaster resilience)

### **2. Global Azure Infrastructure**

* Storage, compute, networking foundations
* Host OS and virtualization layer
* High availability of infrastructure
* Protection against global threats
* Redundancy and resilience within Azure regions

### **3. Compliance Framework**

Azure ensures the underlying cloud environment meets regulatory requirements (e.g., GDPR, ISO, SOC, country-specific standards).

Azure maintains integrity, confidentiality, and availability of the platform.

---

# **What the Customer is Responsible For (Security *in* the Cloud)**

Customers must secure anything they **deploy into Azure**, including:

### **1. Applications**

* Configuring application security
* Applying secure coding practices
* Ensuring workload-level resilience

### **2. Data**

* Protecting data at rest and in transit
* Classifying and labeling data
* Managing backups (depending on service)

### **3. Identity & Access Management**

* User identity protection
* Role-based access control (RBAC)
* Multi-factor authentication (MFA)
* Conditional access policies

### **4. Access & Configuration Controls**

* Managing network rules (NSG, Firewalls)
* Key management (unless using Azure-managed keys)
* Endpoint protection
* Patch management (in IaaS)

In short:
**Azure protects the platform,**
**Customers protect what they put on the platform.**

---

# **Shared Responsibilities**

Some areas require joint ownership between Azure and the customer:

### **1. Security Configuration**

Azure provides the tools (e.g., Azure Security Center, Defender for Cloud),
but the customer must configure and monitor them correctly.

### **2. Compliance**

Azure maintains infrastructure compliance;
customer ensures their workloads and data usage meet regulatory requirements.

### **3. Availability & Business Continuity**

Azure provides options like:

* Availability Zones
* Region Pairs
* Backup Services

But it is the **customer’s job** to architect high-availability designs and disaster recovery plans using these tools.

---

# **Shared Responsibility Across Azure Service Models**

### **IaaS (Infrastructure as a Service)**

Azure manages:

* Datacenter, network, storage, physical hosts

Customer manages:

* OS, applications, data, access, patches

### **PaaS (Platform as a Service)**

Azure manages:

* OS, runtime, platform components

Customer manages:

* Applications, data, access, configurations

### **SaaS (Software as a Service)**

Azure manages:

* Everything except data and identities

Customer manages:

* User access and data governance

---

# **Why Azure’s Shared Responsibility Model Offers Security Advantages**

* Offloads heavy security operations to Azure (datacenter, infrastructure, compliance).
* Reduces operational overhead for organizations with limited resources.
* Helps prevent traditional on-premises security gaps.
* Azure scales security with the latest global standards and threat intelligence.
* Customers can reallocate teams toward innovation instead of infrastructure maintenance.

---

## **Summary**

Azure’s Cloud-Enabled Shared Responsibility Model defines:

* **Azure’s responsibility** → Secure infrastructure, global network, physical environment, compliance
* **Customer’s responsibility** → Secure data, applications, identities, access, configuration
* **Shared responsibility** → Monitoring, compliance, resource configuration, high availability
* Responsibilities change depending on whether the workload uses IaaS, PaaS, or SaaS

