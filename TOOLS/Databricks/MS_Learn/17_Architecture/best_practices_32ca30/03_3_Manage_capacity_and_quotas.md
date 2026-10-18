---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_32ca30/03_3_Manage_capacity_and_quotas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for operational excellence - 3. Manage capacity and quotas

[← 2. Automate deployments and workloads](<02_2_Automate_deployments_and_workloa.md>) · [4. Set up monitoring, alerting, and logging →](<04_4_Set_up_monitoring_alerting_and_l.md>) · section 3/4 of [Best practices for operational excellence](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Best practices for operational excellence on Azure Databricks: automate build and release, standardize workspaces, manage capacity, and monitor operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Manage service limits and quotas

Managing service limits and quotas is important for maintaining a well-functioning infrastructure and preventing unexpected costs. Every service launched on a cloud must take limits into account, such as access rate limits, number of instances, number of users, and memory requirements. For your cloud provider, check the [cloud limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits). Before designing a solution, these limits must be understood.

Specifically, for the Databricks platform, there are different types of limits:

**Databricks platform limits:** These are specific limits for Azure Databricks resources. The limits for the overall platform are documented in [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).

**Unity Catalog limits:** [Unity Catalog resource quotas](https://learn.microsoft.com/en-us/azure/databricks/resources/limits)

**Subscription/account quotas:** Azure Databricks leverages cloud resources for its service. For example, workloads on Azure Databricks run on clusters, for which the Databricks platform starts cloud provider's virtual machines (VM). Cloud providers set default quotas on how many VMs can be started at the same time. Depending on the need, these quotas might need to be adjusted.

For further details, see [Increase VM-family vCPU quotas](https://learn.microsoft.com/en-us/azure/quotas/per-vm-quota-requests).

In a similar way, storage, network, and other cloud services have limitations that must be understood and factored in.

### Invest in capacity planning

Capacity planning involves managing cloud resources such as storage, compute, and networking to maintain performance while optimizing costs. Plan for variations in expected load, which can occur for a variety of reasons, including sudden business changes or even world events. Test load variations, including unexpected ones, to ensure your workloads can scale. Ensure that all regions can scale sufficiently to support the total load if one region fails. Consider:

- Technology and service limitations and cloud constraints. See [Manage capacity and quotas](#3-manage-capacity-and-quotas).
- SLAs to determine the services to be used in the design.
- Cost analysis to determine how much improvement in the application is realized if the cost is increased. Evaluate whether the price is worth the investment.

Understanding and planning for high priority (volume) events is important. If the provisioned cloud resources are not sufficient and workloads can't scale, such increases in volume can cause an outage.
