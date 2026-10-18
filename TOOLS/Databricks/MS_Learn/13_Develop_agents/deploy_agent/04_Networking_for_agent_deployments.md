---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/deploy_agent/04_Networking_for_agent_deployments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy an agent for AI applications (Model Serving) - Networking for agent deployments

[← Retrieve and delete agent deployments](<03_Retrieve_and_delete_agent_deployme.md>) · [Detailed deployment actions →](<05_Detailed_deployment_actions.md>) · section 4/5 of [Deploy an agent for AI applications (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to deploy an agent for your AI application on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your workspace uses Private Link or restricted egress network policies, you must configure network access for agent deployments to succeed. Model serving endpoints require outbound access to download dependencies during the container build process. Agents might also need to reach external APIs at runtime.

For agents deployed on Databricks Apps, see [Deploy apps in Private Link environments](<../../19_Apps/networking/_index.md>) for detailed guidance on configuring DNS or egress policies.

For agents deployed on Model Serving, verify the following:

- **Build-time dependencies:** Your network policy must allow access to package repositories required by your agent's environment, such as `pypi.org` or `files.pythonhosted.org` for Python packages. Azure Databricks logs build failures caused by blocked network access with `network_source_type: ML Build` in the `system.access.outbound_network` system table. See [Validate with model serving](<../../26_Security_compliance/manage_network_policies/04_Verify_network_policy_enforcement.md#model-serving>).
- **Runtime dependencies:** If your agent calls external APIs or services during inference, add those domains to your network policy's allowlist.
- **DNS resolution:** In Private Link environments, verify that your agent can resolve the hostnames of any Azure Databricks services it depends on, such as AI Search or SQL warehouse endpoints.
