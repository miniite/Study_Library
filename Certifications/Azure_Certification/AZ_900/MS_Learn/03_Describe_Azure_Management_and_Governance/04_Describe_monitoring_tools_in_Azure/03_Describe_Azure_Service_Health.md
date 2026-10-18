---
id: "Certifications/Azure_Certification/AZ_900/MS_Learn/03_Describe_Azure_Management_and_Governance/04_Describe_monitoring_tools_in_Azure/03_Describe_Azure_Service_Health"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/MS_Learn/03_Describe_Azure_Management_and_Governance/04_Describe_monitoring_tools_in_Azure"
tools: ["Azure"]
source: "Microsoft Learn (MicrosoftDocs/learn), text CC BY 4.0, images (c) Microsoft - local personal study copy."
---

# Describe Azure Service Health

**L4 Advanced** · [↑ Describe monitoring tools in Azure](<_index.md>) · Part of AZ-900 · Source: Microsoft Learn module `describe-monitoring-tools-azure`

Azure Service Health helps you stay informed about the health of Azure itself and the specific resources you run. It combines three views that narrow in scope from global down to individual resources.

*(image not available: Diagram showing three Azure Service Health views narrowing in scope: Azure Status, Service Health, and Resource Health.)*

## Three health views

 -  **Azure Status** gives you a global picture of Azure health across all services and regions. Check this page when you hear about a widespread outage and want to know whether it affects Azure.
 -  **Service Health** focuses on the Azure services and regions you actually use. Because you're signed in, Service Health knows which services matter to you and shows outages, planned maintenance, and health advisories relevant to your environment. You can set up alerts so you're notified automatically.
 -  **Resource Health** zooms in on individual resources, such as a specific virtual machine. It tells you whether a resource is running normally or experiencing a problem, and whether the issue is on Azure's side or yours.

Used together, these three views give you visibility from broad service events all the way down to a single resource. Historical alerts are also retained so you can spot recurring trends.

## Operational value

When an event affects one of your workloads, Azure Service Health provides links to support so you can respond quickly.
