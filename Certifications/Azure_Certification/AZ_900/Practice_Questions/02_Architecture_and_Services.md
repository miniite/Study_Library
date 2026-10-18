---
id: "Certifications/Azure_Certification/AZ_900/Practice_Questions/02_Architecture_and_Services"
level: 4
type: "note"
tools: ["Azure"]
---

# Practice questions: Azure architecture and services

**L4 Advanced** · [↑ Practice Questions](<_index.md>) · Original questions written for this library from the AZ-900 skills outline, not exam dumps. Study notes: [Azure architecture and services](<../MS_Learn/02_Describe_Azure_Architecture_and_Services/_index.md>)

Try to answer before opening the answer.

**1. What is the correct hierarchy from top to bottom?**

<details><summary>Answer</summary>

**Management groups > Subscriptions > Resource groups > Resources.** Policies and RBAC assigned higher up are inherited downward.

</details>

**2. What is an Availability Zone?**

<details><summary>Answer</summary>

**One or more physically separate datacenters within a region, with independent power, cooling and networking.** Zones protect against datacenter failure; region pairs protect against region failure.

</details>

**3. Which service lets you run containers without managing orchestration infrastructure?**

<details><summary>Answer</summary>

**Azure Container Instances (ACI).** AKS is the managed Kubernetes option when orchestration is needed.

</details>

**4. Which compute option scales on events and bills per execution?**

<details><summary>Answer</summary>

**Azure Functions.** App Service is a PaaS web host; VMs are IaaS.

</details>

**5. What does VNet peering enable?**

<details><summary>Answer</summary>

**Private connectivity between two virtual networks.** VPN Gateway connects on-premises to Azure over the internet; ExpressRoute uses a private connection.

</details>

**6. Which service gives a private, dedicated connection between on-premises and Azure that does not go over the public internet?**

<details><summary>Answer</summary>

**Azure ExpressRoute.** Site-to-site VPN uses the public internet with encryption.

</details>

**7. Which storage redundancy keeps three copies in one datacenter only?**

<details><summary>Answer</summary>

**Locally redundant storage (LRS).** ZRS spans zones, GRS adds a secondary region, GZRS combines zones and geo.

</details>

**8. Which Blob access tier is cheapest to store but slowest to retrieve?**

<details><summary>Answer</summary>

**Archive.** Hot, Cool, Cold and Archive trade storage cost against access cost and latency.

</details>

**9. What is Microsoft Entra ID?**

<details><summary>Answer</summary>

**Cloud-based identity and access management service (formerly Azure Active Directory).** It provides SSO, MFA and Conditional Access.

</details>

**10. Which feature requires more than one verification method to sign in?**

<details><summary>Answer</summary>

**Multi-factor authentication (MFA).** Passwordless goes a step further with biometrics/keys.

</details>

**11. Which principle gives users only the permissions they need?**

<details><summary>Answer</summary>

**Least privilege (via Azure RBAC).** Zero Trust and defense in depth are complementary principles.

</details>

**12. At which layer does Azure Load Balancer operate?**

<details><summary>Answer</summary>

**Layer 4 (transport) - TCP/UDP.** Application Gateway works at Layer 7 (HTTP/S).

</details>
