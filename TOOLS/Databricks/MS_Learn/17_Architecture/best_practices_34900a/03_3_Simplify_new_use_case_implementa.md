---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_34900a/03_3_Simplify_new_use_case_implementa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for interoperability and usability - 3. Simplify new use case implementation

[← 2. Utilize open interfaces and open data formats](<02_2_Utilize_open_interfaces_and_open.md>) · [4. Ensure data consistency and usability →](<04_4_Ensure_data_consistency_and_usab.md>) · section 3/4 of [Best practices for interoperability and usability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Best practices for interoperability and usability on Azure Databricks: define integration standards, use open interfaces and APIs, and simplify the user experience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Provide a self-service experience across the platform

There are several benefits of a platform where users have autonomy to use the tools and capabilities depending on their needs. Investing in creating a self-service platform makes it easy to scale to serve more users and drives greater efficiency by minimizing the need for human involvement to provision users, resolve issues, and process access requests.

The Databricks Data + AI Platform has all the capabilities needed to provide a self-service experience. While there may be a mandatory approval step, the best practice is to fully automate the setup when a business unit requests access to Databricks. Automatically provision their new environment, synchronize users and use SSO for authentication, provide access control to shared data and separate object stores for their own data, and so on. Together with a central data catalog of semantically consistent and business-ready data sets, new business units can quickly and securely access Databricks capabilities and the data they need.

### Use serverless compute

For [serverless compute](<../high_level_architecture.md#serverless>) on the Azure Databricks platform, the compute layer runs in the customer's Databricks account. Cloud administrators no longer need to manage complex cloud environments that require adjusting quotas, creating and maintaining network resources, and connecting to billing sources. Users benefit from near-zero cluster startup latency and improved query concurrency.

### Use predefined compute templates

Predefined templates help control how compute resources can be used or created by users: Limit user cluster creation to prescribed settings or a certain number, simplify the user interface, or control costs by limiting the maximum cost per cluster.

The Data + AI Platform accomplishes this in two ways:

- Provide shared clusters as immediate environments for users. On these clusters, use autoscaling down to a very minimal number of nodes to avoid high idle costs.
- For a standardized environment, use [compute policies](<../best_practices_32ca30/02_2_Automate_deployments_and_workloa.md#standardize-compute-configurations>) to restrict cluster size or features or to define t-shirt-sized clusters (S, M, L).

### Use AI capabilities to increase productivity

In addition to increasing productivity, AI tools can also help identify patterns in errors and provide additional insights based on the input. Overall, incorporating these tools into the development process can greatly reduce errors and facilitate decision-making - leading to faster time to release.

Databricks IQ, the AI-powered knowledge engine, is at the heart of the Data + AI Platform. It leverages Unity Catalog metadata to understand your tables, columns, descriptions, and popular data assets across your organization to deliver personalized answers. It enables several features that improve productivity when working with the platform, such as:

- [Genie Code](<../../11_Genie/features_capabilities.md>) lets you query data through a conversational interface, making you more productive in Databricks. Describe your task in English and let the wizard generate SQL queries, explain complex code, and automatically fix errors.
- [AI-generated comments](<../../06_Data_guides/ai_comments.md>) for any table or table column managed by Unity Catalog speed up the metadata management process. However, AI models are not always accurate and comments must be reviewed before saving. Databricks strongly recommends human review of AI-generated comments to check for inaccuracies.
