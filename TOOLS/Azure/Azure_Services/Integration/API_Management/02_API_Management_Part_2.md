---
id: "TOOLS/Azure/Azure_Services/Integration/API_Management/02_API_Management_Part_2"
level: 4
type: "concept"
topic: "TOOLS/Azure/Azure_Services/Integration/API_Management"
tools: ["Azure"]
---

**L4 Advanced** · [↑ Azure API Management](<_index.md>)

# **Azure API Management – Architecture, Components, and Governance**

### **Table of Contents**

1. Introduction
2. Products

   * Why Products Matter
3. Groups

   * Built-in Groups
   * Custom & External Groups
   * Why Groups Matter
4. Developers

   * Why Developer Identities Matter
5. Workspaces

   * Why Workspaces Matter
6. Policies

   * Why Policies Matter
7. API Management Components

   * 7.1 Azure Service: API Gateway
   * 7.2 Azure Service: Self-Hosted Gateway
   * 7.3 Azure Service: Management Plane
   * 7.4 Developer Portal
   * Why These Components Matter
8. API Management Tiers

   * Classic
   * V2
   * Consumption
   * Why Tiers Matter
9. Integration with Azure Services

   * Why Integration Matters
10. Conclusion

---

# **1. Introduction**

>**Azure API Management (Azure Service: API Management)** is a comprehensive platform that governs APIs across their entire lifecycle.

At its core, each API in APIM is a **collection of operations** mapped to backend services. These operations support:

* URL mapping
* Parameter handling
* Request/response transformations
* Response caching
* Authentication & authorization

API Management helps organizations expose APIs securely, consistently, and efficiently across distributed systems.

This reading explores:

* Products
* Groups
* Developers
* Workspaces
* Policies
* Gateway infrastructure
* Developer portal
* Pricing tiers
* Azure service integrations

---

# **2. Products**

>**Products** are the primary mechanism for **exposing APIs** to developers.

*NOTE:*

"Exposing APIs to developers" means making your API available for other developers or applications to use, in a controlled, documented, and secure manner.

Products define:

* Which APIs are included
* Access level (public or requires subscription key)
* Approval workflow for subscription
* Visibility to specific groups

Products can be:

* **Open** → available without subscription
* **Protected** → require subscription keys
* **Published** → visible to developers through the portal

### **Why Products Matter**

Products act as:

* Packaging units for APIs
* Permission boundaries
* Visibility control mechanisms
* Business-level offerings (e.g., “Gold API Tier,” “Partner APIs”)

They simplify API consumption and govern how APIs are grouped and offered to internal and external developers.

---

# **3. Groups**

>Groups define **who can see and use which products**.

APIM includes built-in groups:

### **Administrators**

* Full control over the APIM instance
* Manage APIs, operations, policies, products
* Azure subscription administrators belong here

### **Developers**

* Authenticated portal users
* Can subscribe to products
* Build applications using published APIs

### **Guests**

* Unauthenticated visitors
* Can view public APIs/definitions
* Cannot invoke APIs without subscription

### **Custom & External Groups**

Admins can:

* Create custom groups
* Use **Microsoft Entra ID** groups for access control
* Assign developers to multiple groups

Example:
Create a **Partner Developers** group for third-party B2B integration.

### **Why Groups Matter**

Groups allow:

* Fine-grained visibility control
* Separation of internal, partner, and public consumers
* Policy enforcement based on group membership
* Scalable access governance model

---

# **4. Developers**

Developers represent user identities within an APIM instance.
They may:

* Sign up via developer portal
* Be invited by administrators
* Authenticate with Microsoft Entra ID

Developers belong to one or more groups and can:

* View exposed products
* Subscribe to APIs
* Obtain API keys
* Monitor their own usage

### **Why Developer Identities Matter**

Developers form the **consumer layer** of your API ecosystem.
APIM ensures:

* Controlled onboarding
* Secure access
* Identity-based analytics
* Governance of API keys and subscriptions

---

# **5. Workspaces**

>Workspaces provide **isolated environments** for decentralized development teams to manage APIs autonomously.

They support:

* Team-level access controls
* Independent API creation and management
* Collaboration within organizational boundaries

### **Why Workspaces Matter**

Workspaces enable:

* Delegated API governance
* Micro-organization structures
* Multi-team parallel development
* Reduced dependency on central admin teams

This is essential for large enterprises.

---

# **6. Policies**

Policies are **rules applied to API requests/responses** at:

* Product level
* API level
* Operation level

Policies can:

* Transform request/response payloads
* Rewrite URLs
* Add/remove headers
* Enforce quotas & rate limits
* Validate tokens
* Cache responses
* Control traffic

Policies are defined using XML.

### **Why Policies Matter**

Policies provide:

* Runtime configurability without code changes
* Uniform governance
* Rapid adaptation to business requirements
* Security hardening
* Performance optimization

Policies are one of APIM’s most powerful capabilities.

---

# **7. API Management Components**

Azure API Management consists of three main components.

---

## **7.1 Azure Service: API Gateway**

The gateway handles **all incoming API requests**.

Responsibilities:

* Routing to correct backend
* Validating API keys & JWT tokens
* Enforcing throttles, quotas, and rate limits
* Applying transformations (policies)
* Caching responses
* Emitting logs/metrics/traces

The gateway is the **execution engine** of APIM.

---

## **7.2 Azure Service: Self-Hosted Gateway**

Allows organizations to deploy the API gateway:

* On-premises
* In other cloud platforms
* In private networks

Used when:

* APIs are hosted outside Azure
* Compliance requires local traffic inspection
* Latency-sensitive workloads require proximity

Provides hybrid consistency with cloud APIM.

---

## **7.3 Azure Service: Management Plane**

The management plane is accessed via:

* Azure portal
* Azure CLI
* ARM templates
* PowerShell
* REST API
* VS Code extensions
* SDKs (Java, Python, .NET, etc.)

It is used to:

* Provision & configure APIM
* Import API schemas (OpenAPI, WSDL, OData, GraphQL, WebSockets, gRPC)
* Package APIs into products
* Set policies
* Access analytics
* Manage developers

---

## **7.4 Developer Portal**

A fully customizable, open-source portal that enables developers to:

* View API documentation
* Test APIs using the interactive console
* Create accounts
* Subscribe to products
* Retrieve API keys
* Download API definitions
* View personal analytics

Supports branding, styling, and self-hosting.

---

## **Why These Components Matter**

Together, these components provide:

* Controlled API exposure
* Monitoring + governance
* Developer enablement
* Enterprise-grade reliability
* Hybrid API management capability

This architecture ensures a secure and scalable API ecosystem.

---

# **8. API Management Tiers**

Azure APIM offers three sets of pricing tiers.

---

## **Classic Tiers**

* Developer
* Basic
* Standard
* Premium

Premium supports:

* Multi-region
* VNet integration
* Higher throughput
* Advanced security

---

## **V2 Tiers**

New generation with:

* Fast provisioning
* Faster scaling
* Basic v2 → for dev/test
* Standard v2 → for production

---

## **Consumption Tier**

A **serverless**, pay-per-execution API gateway.
Ideal for:

* Microservices
* Event-driven systems
* Highly variable traffic

---

## **Why Tiers Matter**

Different tiers allow organizations to:

* Start small
* Scale globally
* Optimize cost
* Match API hosting with workload patterns

APIM fits both startups and large enterprises.

---

# **9. Integration with Azure Services**

Azure API Management integrates with:

### **Security**

* Azure Key Vault → store certificates/secrets
* Microsoft Entra ID → identity & authorization
* Azure Defender for APIs
* Azure DDoS Protection

### **Monitoring**

* Azure Monitor
* Application Insights
* Event Hubs (for streaming logs/events)

### **Networking**

* Virtual Networks
* Private Endpoints
* Application Gateway

### **Azure Compute for API Hosting**

* Azure Functions
* Azure Logic Apps
* Azure App Service
* Azure Service Fabric
* Azure OpenAI Service

### **Why Integration Matters**

These integrations enable:

* End-to-end governance
* Secure, compliant API exposure
* Enterprise observability
* Simplified networking
* Rapid backend development

APIM becomes the **central gateway** for all of an organization’s APIs.

---

# **10. Conclusion**

Azure API Management is a complete enterprise API governance and orchestration platform.
It offers robust features for:

* Security
* Transformation
* Monitoring
* Developer onboarding
* Hybrid deployments
* API lifecycle management

With its integrations, policies, self-hosted gateway, and developer portal, APIM provides a unified, scalable, and secure foundation for modern API ecosystems.

