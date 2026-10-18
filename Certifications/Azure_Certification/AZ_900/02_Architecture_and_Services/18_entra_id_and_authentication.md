---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/18_entra_id_and_authentication"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=1560"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Microsoft Entra ID Authentication and MFA

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Azure Migrate Data Box and File Transfer Tools](<17_migration_and_file_transfer_tools.md>) · [External Identities B2B B2C and Conditional Access →](<19_external_identities_and_conditional_access.md>)

<!-- explainer:start -->
> Microsoft Entra ID and Entra Domain Services, authentication versus authorization, SSO and multi-factor authentication.
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([26:00-32:00](https://youtu.be/EDE7auxyeX8?t=1560)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Microsoft Entra ID

Previously **Azure Active Directory**. A cloud-based **identity and access management** service: employees sign in to Microsoft 365, the Azure portal, thousands of SaaS apps, and internal/cloud apps. You manage the identities; Microsoft guarantees global availability. It detects suspicious sign-ins (unusual location or unknown device) at no extra cost. Depending on licence you get: authentication, **self-service password reset**, **multi-factor authentication**, B2B, application and device management.

## Microsoft Entra Domain Services

Managed domain services (domain join, group policy) in the cloud **without running domain controllers**. Useful for older cloud apps that cannot use modern sign-in; works with Entra ID so users keep their credentials. Eases lift-and-shift from on-premises.

## Authentication vs authorization

- **Authentication** - proving who you are (airport check-in with ID). Methods: passwords, **single sign-on (SSO)**, **MFA**, **passwordless**.
- **Authorization** - what you may do/access once identified (the boarding pass says which seat).

## Multi-factor authentication (MFA)

Requires two or more factors, which protects against password compromise:

- **Something you know** (password, answer),
- **Something you have** (code on your phone, a token),
- **Something you are** (fingerprint, face).

## Check yourself

1. Entra ID was formerly called? *(Azure Active Directory)*
2. Name the three MFA factor categories. *(know, have, are)*
3. Authentication or authorization decides which resources you may modify? *(authorization)*

## Slides and screenshots (7)

**[26:04](https://youtu.be/EDE7auxyeX8?t=1564)**

![Microsoft Entra ID Authentication and MFA 26:04](<../_media/v4_055_26m04s.jpg>)

**[26:34](https://youtu.be/EDE7auxyeX8?t=1594)**

![Microsoft Entra ID Authentication and MFA 26:34](<../_media/v4_056_26m34s.jpg>)

**[28:20](https://youtu.be/EDE7auxyeX8?t=1700)**

![Microsoft Entra ID Authentication and MFA 28:20](<../_media/v4_057_28m20s.jpg>)

**[29:32](https://youtu.be/EDE7auxyeX8?t=1772)**

![Microsoft Entra ID Authentication and MFA 29:32](<../_media/v4_058_29m32s.jpg>)

**[29:54](https://youtu.be/EDE7auxyeX8?t=1794)**

![Microsoft Entra ID Authentication and MFA 29:54](<../_media/v4_059_29m54s.jpg>)

**[30:44](https://youtu.be/EDE7auxyeX8?t=1844)**

![Microsoft Entra ID Authentication and MFA 30:44](<../_media/v4_060_30m44s.jpg>)

**[31:54](https://youtu.be/EDE7auxyeX8?t=1914)**

![Microsoft Entra ID Authentication and MFA 31:54](<../_media/v4_061_31m54s.jpg>)
