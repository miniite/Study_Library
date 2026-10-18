---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/iac/04_Design_deployment_patterns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 7: Plan Infrastructure as Code approach - Design deployment patterns

[← Design deployment approach](<03_Design_deployment_approach.md>) · [Infrastructure as Code recommendations →](<05_Infrastructure_as_Code_recommendat.md>) · section 4/6 of [Phase 7: Plan Infrastructure as Code approach](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Design Infrastructure as Code strategy using Terraform, Declarative Automation Bundles, and cloud-native tools to automate Azure Databricks deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Pattern 1: Workspace deployment pattern

Create Terraform modules for common workspace deployment patterns mapped to personas and use cases.

**Example workspace patterns**

- **Data engineering workspace**: Classic compute, customer-managed VPC, Lakeflow pipelines enabled.
- **Analytics workspace**: Serverless compute, SQL warehouses, BI integrations.
- **ML workspace**: GPU clusters, ML runtime, MLflow enabled.
- **Production workspace**: High availability, Private Link, customer-managed keys.

**Benefits**

- Consistent deployments across environments.
- Reduced configuration errors.
- Faster provisioning of new workspaces.
- Clear separation of concerns by persona.

### Pattern 2: Environment promotion pattern

Create patterns for promoting workloads from development to staging to production.

**Environment promotion workflow**

1. **Development**: Deploy to dev workspace using Declarative Automation Bundles with dev configuration
2. **Staging**: Promote to staging workspace, run integration tests
3. **Production**: Promote to production workspace after approval

**Best practices**

- Use Declarative Automation Bundles for environment-specific configurations.
- Automate promotion through CI/CD pipelines.
- Require approval gates for production deployments.
- Test in staging before production promotion.

### Pattern 3: Reusable modules pattern

Build a library of Terraform modules as building blocks for common patterns.

**Example modules**

- **Workspace module**: Deploys workspace with network, storage, and Unity Catalog attachment.
- **Unity Catalog catalog module**: Creates catalog with schemas and grants.
- **Cluster policy module**: Defines cluster policies for different teams or use cases.
- **Network module**: Creates VPC/VNet with subnets, NAT, and firewall rules.

**Benefits**

- Reduces code duplication.
- Establishes organizational standards.
- Simplifies maintenance and updates.
- Enables self-service for teams.
