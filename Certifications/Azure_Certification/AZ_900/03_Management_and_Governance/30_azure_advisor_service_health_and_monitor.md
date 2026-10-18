---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/30_azure_advisor_service_health_and_monitor"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=2219"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Azure Advisor Service Health and Azure Monitor

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Azure Resource Manager Infrastructure as Code and Bicep](<29_arm_infrastructure_as_code_and_bicep.md>) · 

<!-- explainer:start -->
> Advisor recommendations, the three parts of Service Health, and Azure Monitor metrics, logs, alerts and action groups.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([36:59-43:10](https://youtu.be/dHdvHqKCPHw?t=2219)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Azure Advisor

Evaluates your resources and recommends how to improve **reliability, security, performance, operational excellence/efficiency and cost**. You can act, postpone or dismiss each recommendation; view in the portal or API; set notifications for new recommendations.

## Azure Service Health (three services)

1. **Azure status** - broad, global status page of all services in all regions (wide-impact incidents).
2. **Service Health** - personalized view of the **services and regions you use**: outages, planned maintenance, health advisories; configure **alerts**.
3. **Resource Health** - health of an **individual resource** (e.g. one specific VM).

## Azure Monitor

A platform to **collect, analyze, visualize and act on** telemetry from Azure, on-premises and multi-cloud resources (e.g. VMs at other providers).

- **Metric alerts** - near real-time, numeric thresholds (e.g. VM CPU > 80%).
- **Log alerts** - complex logic over data from multiple sources.
- **Action groups** - reusable collection of notification and action settings (who is notified, what runs); shared by alerts in Azure Monitor, Service Health and Advisor.

## Session recap

Cost: Pricing Calculator, tags, Cost Management. Governance: Policy, locks, Purview, Service Trust Portal. Deployment: portal, PowerShell, CLI, Arc, ARM/Bicep. Monitoring: Advisor, Service Health, Monitor.

## Check yourself

1. Which tool tells you about a single VM's health? *(Resource Health)*
2. Which Azure service gives cost/security/performance recommendations? *(Azure Advisor)*
3. What is an action group? *(a set of notifications/actions triggered by alerts)*

## Slides and screenshots (7)

**[37:02](https://youtu.be/dHdvHqKCPHw?t=2222)**

![Azure Advisor Service Health and Azure Monitor 37:02](<../_media/v5_057_37m02s.jpg>)

**[37:10](https://youtu.be/dHdvHqKCPHw?t=2230)**

![Azure Advisor Service Health and Azure Monitor 37:10](<../_media/v5_058_37m10s.jpg>)

**[38:00](https://youtu.be/dHdvHqKCPHw?t=2280)**

![Azure Advisor Service Health and Azure Monitor 38:00](<../_media/v5_059_38m00s.jpg>)

**[39:30](https://youtu.be/dHdvHqKCPHw?t=2370)**

![Azure Advisor Service Health and Azure Monitor 39:30](<../_media/v5_060_39m30s.jpg>)

**[40:00](https://youtu.be/dHdvHqKCPHw?t=2400)**

![Azure Advisor Service Health and Azure Monitor 40:00](<../_media/v5_061_40m00s.jpg>)

**[40:06](https://youtu.be/dHdvHqKCPHw?t=2406)**

![Azure Advisor Service Health and Azure Monitor 40:06](<../_media/v5_062_40m06s.jpg>)

**[41:38](https://youtu.be/dHdvHqKCPHw?t=2498)**

![Azure Advisor Service Health and Azure Monitor 41:38](<../_media/v5_063_41m38s.jpg>)
