---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/debug_agent/01_Author_agents_using_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug a custom code agent - Author agents using best practices

[← overview](<_index.md>) · [Debug local development issues →](<02_Debug_local_development_issues.md>) · section 1/7 of [Debug a custom code agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to debug common issues when deploying agents on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following best practices when authoring agents:

- **Enable MLflow tracing**: Follow the best practices in [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>). Enable [MLflow trace autologging](<../automatic_tracing/_index.md>) to make your agents easier to debug.
- **Document tools clearly**: Clear tool and parameter descriptions ensure your agent understands your tools and uses them appropriately. See [Create and test a function](<../create_custom_tool/_index.md>).
- **Add timeouts and token limits to LLM calls**: Add timeouts and token limits to the LLM calls in your code to avoid delays caused by long-running steps.
  - If your agent uses the [OpenAI client](<../agent_authentication_model_serving/_index.md>) to query a Azure Databricks LLM serving endpoint, set custom timeouts on the serving endpoint calls as needed.
- **Validate configuration before deployment**: Run `databricks bundle validate` before you deploy to catch YAML configuration issues early. This helps identify mismatched resource references, invalid permissions, and syntax errors.
- **Test locally first**: Use local development to catch issues before you deploy. Start your agent server locally, test with sample requests, and verify that MLflow traces appear correctly before you deploy to Databricks Apps.
