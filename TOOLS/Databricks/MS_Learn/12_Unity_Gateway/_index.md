---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
level: 4
type: "topic"
tools: ["Databricks"]
---

# Unity Gateway

[↑ Microsoft Learn: Azure Databricks](<../_index.md>)

<!-- explainer:start -->
> **Unity Gateway** - 102 Microsoft Learn pages on Azure Databricks. Overview/concept pages first, then tutorials, how-tos, reference.
<!-- explainer:end -->

| # | Note | Type | Parts |
|---|---|---|---|
| 1 | [Databricks-hosted inference](<foundation_model_overview/_index.md>) | overview | 2 |
| 2 | [Databricks Foundation Model APIs](<foundation_model_apis.md>) | overview | 1 |
| 3 | [Provider native APIs](<provider_native_apis.md>) | overview | 1 |
| 4 | [Model providers external to Databricks](<model_provider_services.md>) | overview | 1 |
| 5 | [Governance for model serving endpoints (legacy)](<overview_serving_endpoints.md>) | overview | 1 |
| 6 | [Unity Gateway observability](<observability.md>) | overview | 1 |
| 7 | [Unity Gateway concepts](<concepts.md>) | concept-article | 1 |
| 8 | [Discover models in Unity Catalog](<pretrained_models.md>) | concept-article | 1 |
| 9 | [Model units in provisioned throughput](<model_units.md>) | concept-article | 1 |
| 10 | [Skills support in Unity Gateway](<uc_skills.md>) | concept-article | 1 |
| 11 | [Tutorial: Control a coding agent's model access with Unity Gateway](<govern_coding_agent_models.md>) | tutorial | 1 |
| 12 | [Tutorial: Control a coding agent's GitHub MCP access](<govern_coding_agent_tutorial.md>) | tutorial | 1 |
| 13 | [Govern models and MCPs with GRANT policies](<govern_access_to_models_with_grant_policies/_index.md>) | tutorial | 4 |
| 14 | [Tutorial: Discover and use Unity Gateway Skills](<use_uc_skills.md>) | tutorial | 1 |
| 15 | [Tutorial: Create and share Unity Gateway Skills](<create_share_uc_skills.md>) | tutorial | 1 |
| 16 | [Tutorial: Track foundation model spend by user, team, or project](<track_cost_tutorial/_index.md>) | tutorial | 5 |
| 17 | [Tutorial: Add service policy guardrails to a model service](<moderate_tutorial/_index.md>) | tutorial | 5 |
| 18 | [Unity Gateway](<unity_gateway.md>) | landing-page | 1 |
| 19 | [Unity Gateway quickstart](<quickstart.md>) | get-started | 1 |
| 20 | [Get started with coding agents](<coding_agent_quickstart.md>) | how-to | 1 |
| 21 | [Connect Claude Code](<coding_agent_claude/_index.md>) | integration | 4 |
| 22 | [Connect Codex](<coding_agent_codex/_index.md>) | integration | 5 |
| 23 | [Connect Cursor](<coding_agent_cursor.md>) | integration | 1 |
| 24 | [Connect GitHub Copilot CLI](<coding_agent_copilot.md>) | integration | 1 |
| 25 | [Connect Gemini](<coding_agent_gemini.md>) | integration | 1 |
| 26 | [Connect OpenCode](<coding_agent_opencode.md>) | integration | 1 |
| 27 | [Connect Pi](<coding_agent_pi.md>) | integration | 1 |
| 28 | [Select models or use Smart Routing](<coding_agent_model_selection.md>) | how-to | 1 |
| 29 | [Add tools and skills](<coding_agent_mcp_skills/_index.md>) | how-to | 3 |
| 30 | [Set up model capacity](<coding_agent_bring_your_own_providers.md>) | how-to | 1 |
| 31 | [Configure coding agents](<coding_agent_configure_govern.md>) | how-to | 1 |
| 32 | [Roll out coding agents](<coding_agent_rollout.md>) | how-to | 1 |
| 33 | [Monitor coding agent activity](<coding_agent_observability.md>) | how-to | 1 |
| 34 | [Control spending](<coding_agent_costs.md>) | how-to | 1 |
| 35 | [Priority pay-per-token for Foundation Model APIs](<priority_mode.md>) | how-to | 1 |
| 36 | [On-demand provisioned throughput Foundation Model APIs](<deploy_prov_throughput_foundation_model_apis.md>) | how-to | 1 |
| 37 | [Conduct your own LLM endpoint benchmarking](<prov_throughput_run_benchmark.md>) | how-to | 1 |
| 38 | [Reserve provisioned throughput on Foundation Model APIs](<reserved_provisioned_throughput/_index.md>) | how-to | 8 |
| 39 | [Foundation Model APIs limits and quotas](<limits/_index.md>) | limits-and-quotas | 5 |
| 40 | [Foundation Model APIs compliance and security](<compliance.md>) | feature-guide | 1 |
| 41 | [Web search on Azure Databricks](<web_search.md>) | feature-guide | 1 |
| 42 | [Query foundation and embedding models](<query_model_services.md>) | how-to | 1 |
| 43 | [Query with the OpenAI Responses API](<query_openai_responses.md>) | how-to | 1 |
| 44 | [Query with the Anthropic Messages API](<query_anthropic_messages.md>) | how-to | 1 |
| 45 | [Query with the Google Gemini API](<query_gemini_api.md>) | how-to | 1 |
| 46 | [Query models with the TypeSafe System One API](<query_systemone_models.md>) | how-to | 1 |
| 47 | [Query external model providers (model provider services)](<query_model_provider_services.md>) | how-to | 1 |
| 48 | [Request tagging](<request_tagging.md>) | how-to | 1 |
| 49 | [Query a chat model](<query_chat_models/_index.md>) | how-to | 2 |
| 50 | [Query a model with the Open Responses API](<query_open_responses_models.md>) | how-to | 1 |
| 51 | [Query an embedding model](<query_embedding_models.md>) | how-to | 1 |
| 52 | [Query vision models](<query_vision_models/_index.md>) | how-to | 3 |
| 53 | [Function calling on Azure Databricks](<function_calling/_index.md>) | feature-guide | 3 |
| 54 | [Structured outputs on Azure Databricks](<structured_outputs.md>) | feature-guide | 1 |
| 55 | [Query reasoning models](<query_reason_models/_index.md>) | how-to | 3 |
| 56 | [Create and manage providers with Model Provider Services](<create_model_provider_services/_index.md>) | how-to | 10 |
| 57 | [Claude Max and Anthropic Enterprise support](<claude_max_anthropic_enterprise_support.md>) | how-to | 1 |
| 58 | [Configure routing and fallbacks for models](<configure_traffic_splitting.md>) | how-to | 1 |
| 59 | [Apply rate limits to model and MCP services](<rate_limits.md>) | how-to | 1 |
| 60 | [Discover and govern access to model services](<govern_model_services.md>) | how-to | 1 |
| 61 | [Discover and govern access to external model providers (model provider services)](<govern_model_provider_services.md>) | how-to | 1 |
| 62 | [Custom model services](<model_services/_index.md>) | how-to | 7 |
| 63 | [Migrate to Unity Gateway](<migrate_to_unity_gateway/_index.md>) | how-to | 3 |
| 64 | [Use foundation models](<score_foundation_models/_index.md>) | how-to | 6 |
| 65 | [Create foundation model serving endpoints](<create_foundation_model_endpoints/_index.md>) | how-to | 3 |
| 66 | [Foundation model Unity Catalog permissions](<model_uc_permissions.md>) | feature-guide | 1 |
| 67 | [External models](<external_models/_index.md>) | feature-guide | 15 |
| 68 | [Configure governance on model serving endpoints (legacy)](<configure_ai_gateway_endpoints/_index.md>) | how-to | 3 |
| 69 | [Log requests and responses for serving endpoints (legacy)](<inference_tables_serving_endpoints/_index.md>) | feature-guide | 8 |
| 70 | [MCPs](<mcp_tools.md>) | landing-page | 1 |
| 71 | [Databricks-provided MCPs](<built_in_mcp_services/_index.md>) | feature-guide | 3 |
| 72 | [Genie One MCP server](<genie_mcp.md>) | how-to | 1 |
| 73 | [Databricks SQL MCP server](<databricks_sql.md>) | feature-guide | 1 |
| 74 | [Genie Agent MCP server](<genie_agent.md>) | feature-guide | 1 |
| 75 | [AI Search MCP server (legacy)](<ai_search.md>) | feature-guide | 1 |
| 76 | [Unity Catalog functions MCP server (legacy)](<uc_functions.md>) | feature-guide | 1 |
| 77 | [External MCP servers](<register_mcp_service.md>) | how-to | 1 |
| 78 | [Custom MCP servers](<custom_mcp.md>) | feature-guide | 1 |
| 79 | [Govern an MCP](<govern_mcp_service/_index.md>) | how-to | 4 |
| 80 | [Govern skills](<govern_skills.md>) | how-to | 1 |
| 81 | [Track model usage](<usage_tracking/_index.md>) | how-to | 5 |
| 82 | [Monitor all AI activity using the unified trace table](<unified_trace_table/_index.md>) | feature-guide | 8 |
| 83 | [Log requests and responses to inference tables](<inference_tables.md>) | feature-guide | 1 |
| 84 | [Analyze Unity Gateway cost](<cost_observability/_index.md>) | feature-guide | 4 |
| 85 | [Manage budgets for Unity Gateway](<budgets.md>) | feature-guide | 1 |
| 86 | [Track model service and provider lineage](<ai_gateway_service_lineage.md>) | how-to | 1 |
| 87 | [Register agents (agent services)](<agent_services.md>) | how-to | 1 |
| 88 | [Supported coding agents](<coding_agent_supported_agents.md>) | reference | 1 |
| 89 | [ug CLI reference](<coding_agent_ug_cli.md>) | reference | 1 |
| 90 | [Coding agent configuration schema](<coding_agent_config_schema/_index.md>) | reference | 3 |
| 91 | [Model availability by region](<model_region_availability.md>) | reference | 1 |
| 92 | [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>) | reference | 54 |
| 93 | [Foundation model REST API reference](<api_reference/_index.md>) | reference | 6 |
| 94 | [Applicable model terms](<acceptable_use_models.md>) | reference | 1 |
| 95 | [OpenAI high risk use case mitigation requirements](<open_ai_mitigation_requirements.md>) | reference | 1 |
| 96 | [AI models maintenance policy](<retired_models_policy/_index.md>) | reference | 2 |
| 97 | [Foundation model serving endpoints (legacy)](<foundation_model_endpoints_legacy.md>) | reference | 1 |
| 98 | [Managed OAuth providers](<managed_oauth.md>) | reference | 1 |
| 99 | [MCP API and SDK reference](<mcp_service_reference/_index.md>) | reference | 8 |
| 100 | [MCP authentication and networking](<authentication_networking.md>) | reference | 1 |
| 101 | [Skills API and SDK reference](<skill_reference/_index.md>) | reference | 7 |
| 102 | [Unified trace table schema reference](<unified_trace_table_reference.md>) | reference | 1 |
