---
id: "Certifications/Azure_Certification/AZ_900/Source_Validation/Image_Answer_Pass"
level: 4
type: "topic"
tools: ["Azure"]
---

# Image-only answers: what the second pass found

[↑ Source validation](<_index.md>)

> Follow-up to the [validation report](<_index.md>). About 120 hotspot and drag-and-drop questions kept their answer only in a picture (green boxes or placed tiles). I pulled the embedded images, built 34 contact sheets (`_pipeline/scripts/29_az900_extract_answer_images.py`) and read every one. The question text is not copied here; this page records what the answers say about the master.

## Result

- **120 questions flagged, 114 images located** (6 questions could not be matched to a page). 250 images read, about 30 of them just the vendor logo.
- **Almost every marked answer agrees with the master** and with the [gap-fill addendum](<Gap_Fill_Addendum.md>). Nothing in the master needed correcting.
- **Two marked answers are wrong or doubtful** (below).
- **One small topic was missing** and is added here (access reviews).
- A large share of the picture questions are **not AZ-900 at all**. They come from the Microsoft 365 fundamentals exam and are out of scope.

## Facts confirmed by the image answers

| Area | What the answers show | In master? |
|---|---|---|
| Support plans | Every plan except **Basic** lets you open a support request (Developer, Standard, Professional Direct, Premier) | Added in addendum |
| PaaS web apps | No full OS control; automatic platform scaling; ongoing development services | Yes |
| IaaS / PaaS / SaaS | VM = IaaS, Azure SQL Database = PaaS, Dynamics 365 = SaaS, App Service = PaaS | Yes |
| Benefits | Scalability = resources provisioned dynamically; Geo-distribution = deploy to multiple regions; Agility = develop and launch quickly; Predictability = calculate cost | Yes |
| Elasticity vs agility vs DR | Elasticity = dynamically scale; Agility = quickly deploy and reconfigure; DR = restore after outage | Yes |
| Site Recovery | Provides **disaster recovery** | Yes |
| Hybrid networking | ExpressRoute = private connection; VNet peering = join virtual networks; VPN gateway = encrypted connection over public network | Yes |
| Storage account tiers | Archive tier is **set per blob, not per account**; Hot suits frequently modified data; Cool is **not** for long-term backup (Archive is); Cool can be the account default | Yes |
| Premium storage accounts | Can be Azure file shares, block blobs and page blobs; **not** general-purpose v2 | Yes |
| Redundancy order | LRS, then ZRS, then GRS by increasing cost and durability | Yes |
| Blob storage | Optimised for very large unstructured objects | Yes |
| Data services | Synapse = data warehouse, Cosmos DB = global NoSQL, HDInsight = managed Hadoop | Yes |
| IoT | IoT Hub = bidirectional device messaging, IoT Central = SaaS, Azure Sphere = hardware plus software security | Yes |
| ARM templates | JSON; deployable from the portal; define infrastructure as code; one template can deploy many resources | Yes |
| Governance features | Policy restricts allowed VM types; Tags identify cost centres; Blueprints deploy a whole environment; locks must be removed before deleting | Yes |
| Shared responsibility | Patches and updates = compute (customer for IaaS); MFA = identity and access; cameras = physical (Microsoft) | Yes |
| Privacy documents | Privacy Statement = what data is collected; Data Protection Addendum = legal terms on processing; Online Services Terms = processing and security terms | Addendum |
| Identity | MFA, SSO, authorization defined correctly; security question at sign-in = MFA | Yes |
| Identity protection | Anonymous IP and unfamiliar location are risk signals; **Defender for Identity (ATP)** monitors with sensors; **Identity Protection** drives conditional MFA | Yes (rename table in addendum) |
| Service Health | Shows health of all services and can alert, but **cannot prevent** a failure | Yes |
| Portal blades | Monitor = service health view, Marketplace = VM images, Advisor = security recommendations | Yes |
| Network | NSG controls ports (for example TCP 8080); DDoS Protection works at the **networking layer** | Yes |
| Activity Log | Shows who stopped a VM | Addendum |
| Cost | CapEx/OpEx flexibility; two VMs of the same size do **not** always cost the same; a stopped VM still incurs **storage** cost | Yes (see note below) |
| Resource groups | No nesting; a VM belongs to one group; a group can span regions | Yes |
| Moving resources | VMs can be moved to another subscription | Yes |
| Tools | PowerShell modules install on macOS; Cloud Shell runs in a browser on Linux; the portal works on any OS; Cloud Shell needs no install; Azure CLI is **not** preinstalled on Windows 11 | Yes |
| Sovereign cloud | Azure Government: US government entities and US government contractors | Yes |

## Doubtful or wrong marked answers

| Question | Marked answer | Better answer |
|---|---|---|
| "Send email alerts when the cost of the billing period exceeds a limit" | Advisor recommendations (green) | **Budget alerts** in Cost Management. A text-answer copy of the same question says Budget alerts |
| ExpressRoute: "traffic between Azure services in the same region is always free" | Yes | Be careful. Inbound is free and outbound is metered, but "always free" wording on data movement is risky. Zone-to-zone and peering traffic can be charged |

A third item is only a wording point: the "stopped VM" statement is **Yes** (you still pay for disks) but a **deallocated** VM stops compute billing. The master mentions deallocation once; the rule is worth knowing.

## One small gap found: access reviews

Not in the master. One drag-and-drop asked for the order of steps to review group membership.

- **Access reviews** (Microsoft Entra ID Governance, Entra ID P2) let you periodically confirm who still needs access to groups or apps.
- Steps: create an **access review**, choose the scope (for example a group), **set reviewers** (group owners, selected users or members reviewing themselves), then let reviewers approve or deny.
- Part of the identity-governance family with **Privileged Identity Management (PIM)** and **entitlement management**.

## Out-of-scope content in the dumps

These appeared only as picture questions and are **Microsoft 365 / MS-900**, not AZ-900. They are not worth adding to the master:

- Microsoft Teams, Stream, Yammer, OneDrive, SharePoint, Exchange Online and Power Automate scenarios
- Windows servicing channels, update rings, Windows Update for Business, SCCM, Autopilot
- Office update channels (targeted vs standard release), Exchange Web Services throttling
- Windows Insider builds and deployment rings
- Dynamics 365 licensing

## Not recovered

- 6 flagged questions could not be matched to a page in the PDF.
- One question's dropdown answer image (which tools run on Windows, Ubuntu and macOS) was not embedded. The answer is "CLI, portal and PowerShell" for all three.
- Several marks were red boxes rather than green fills; they were read by eye, so treat them as likely, not certain.
