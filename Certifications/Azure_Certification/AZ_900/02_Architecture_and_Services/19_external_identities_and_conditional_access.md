---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/19_external_identities_and_conditional_access"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=1920"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# External Identities B2B B2C and Conditional Access

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Microsoft Entra ID Authentication and MFA](<18_entra_id_and_authentication.md>) · [Azure Role-Based Access Control →](<20_azure_rbac.md>)

<!-- explainer:start -->
> Entra External Identities (B2B guests, B2C customers) and conditional access policies driven by sign-in signals.
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([32:00-36:00](https://youtu.be/EDE7auxyeX8?t=1920)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## External identities

Users, devices or services **outside your organization**. Entra External Identities covers every way to interact securely with them. External users sign in with their own credentials (corporate or government identity, or social identities such as Google/Facebook/Microsoft Account).

| | **B2B** (business-to-business) | **B2C** (business-to-customer) |
|---|---|---|
| For | Partners, suppliers, vendors you collaborate with | Customers using your apps/APIs |
| How | Invite guest users into your tenant | Customers register/sign in with social, enterprise or local accounts |
| Notes | Guests keep their own identity | Separate service on the same technology; scales to millions of users and billions of authentications a day; handles threats such as DoS and password spraying |

## Conditional access

Entra ID tool that **allows, blocks or requires MFA** based on **signals**: user identity, **location**, **device** (and others). Users in a known location may skip the second factor; unusual signals or an unknown location can trigger MFA. Process: collect signals -> make a decision -> enforce it. Lets users be productive anywhere while adding granular protection.

## Check yourself

1. Which feature invites a partner's staff into your tenant? *(B2B)*
2. Which is built for customer-facing apps? *(B2C)*
3. Three signals used by conditional access? *(user identity, location, device)*

## Slides and screenshots (2)

**[33:46](https://youtu.be/EDE7auxyeX8?t=2026)**

![External Identities B2B B2C and Conditional Access 33:46](<../_media/v4_062_33m46s.jpg>)

**[35:06](https://youtu.be/EDE7auxyeX8?t=2106)**

![External Identities B2B B2C and Conditional Access 35:06](<../_media/v4_063_35m06s.jpg>)
