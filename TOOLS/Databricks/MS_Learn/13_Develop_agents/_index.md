---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
level: 4
type: "topic"
tools: ["Databricks"]
---

# Develop agents

[↑ Microsoft Learn: Azure Databricks](<../_index.md>)

<!-- explainer:start -->
> **Develop agents** - 196 Microsoft Learn pages on Azure Databricks. Overview/concept pages first, then tutorials, how-tos, reference.
<!-- explainer:end -->

| # | Note | Type | Parts |
|---|---|---|---|
| 1 | [Agent memory and sessions](<stateful_agents.md>) | overview | 1 |
| 2 | [Databricks AI Search](<ai_search/_index.md>) | overview | 8 |
| 3 | [Detect and monitor issues across MLflow traces](<analyze_traces.md>) | overview | 1 |
| 4 | [Collect feedback and build datasets](<human_feedback.md>) | overview | 1 |
| 5 | [Evaluate and improve](<eval_monitor.md>) | overview | 1 |
| 6 | [Scorers and LLM judges](<scorers.md>) | overview | 1 |
| 7 | [Built-in LLM judges](<judges.md>) | overview | 1 |
| 8 | [Code-based scorers](<custom_scorers.md>) | overview | 1 |
| 9 | [Third-party scorers](<third_party_scorers.md>) | overview | 1 |
| 10 | [Manage your agent's prompts](<prompt_version_mgmt.md>) | overview | 1 |
| 11 | [Prompt Registry](<prompt_registry.md>) | overview | 1 |
| 12 | [MLflow Prompt Optimization (beta)](<automatically_optimize_prompts.md>) | overview | 1 |
| 13 | [Monitor in production](<monitor_in_production.md>) | overview | 1 |
| 14 | [What is Agent Bricks?](<concepts/_index.md>) | concept-article | 5 |
| 15 | [RAG (Retrieval Augmented Generation) on Azure Databricks](<retrieval_augmented_generation.md>) | concept-article | 1 |
| 16 | [Build an unstructured data pipeline for RAG](<quality_data_pipeline_rag/_index.md>) | concept-article | 5 |
| 17 | [RAG chain for inference](<fundamentals_inference_chain_rag.md>) | concept-article | 1 |
| 18 | [Introduction to evaluation & monitoring RAG applications](<fundamentals_evaluation_monitoring_rag.md>) | concept-article | 1 |
| 19 | [Improve RAG application quality](<quality_overview.md>) | concept-article | 1 |
| 20 | [Improve RAG chain quality](<quality_rag_chain/_index.md>) | concept-article | 5 |
| 21 | [Define “quality”: Evaluation sets](<evaluate_define_quality.md>) | concept-article | 1 |
| 22 | [Assess performance: Metrics that matter](<evaluate_assess_performance.md>) | concept-article | 1 |
| 23 | [Enable measurement: Supporting infrastructure](<evaluate_enable_measurement.md>) | concept-article | 1 |
| 24 | [Deploy agents on Azure Databricks](<deploy.md>) | concept-article | 1 |
| 25 | [Agent Server](<agent_server/_index.md>) | concept-article | 7 |
| 26 | [Agent Runtime](<agent_runtime.md>) | concept-article | 1 |
| 27 | [Databricks Sandbox](<sandbox.md>) | concept-article | 1 |
| 28 | [Create and manage sandboxes with the SDK](<sandbox_usage_guide.md>) | concept-article | 1 |
| 29 | [MLflow Tracing Integrations](<integrations/_index.md>) | concept-article | 3 |
| 30 | [Tracing AG2](<ag2.md>) | concept-article | 1 |
| 31 | [Tracing Agno](<agno.md>) | concept-article | 1 |
| 32 | [Tracing Anthropic](<anthropic.md>) | concept-article | 1 |
| 33 | [Tracing Claude Code](<claude_code.md>) | concept-article | 1 |
| 34 | [Tracing AutoGen](<autogen.md>) | concept-article | 1 |
| 35 | [Tracing Amazon Bedrock with MLflow](<bedrock/_index.md>) | concept-article | 4 |
| 36 | [Tracing CrewAI](<crewai.md>) | concept-article | 1 |
| 37 | [Tracing Databricks Foundation Models](<databricks_foundation_models.md>) | concept-article | 1 |
| 38 | [Tracing DeepSeek](<deepseek.md>) | concept-article | 1 |
| 39 | [Tracing DSPy](<dspy.md>) | concept-article | 1 |
| 40 | [Tracing Gemini](<gemini.md>) | concept-article | 1 |
| 41 | [Tracing Groq](<groq.md>) | concept-article | 1 |
| 42 | [Tracing Haystack](<haystack.md>) | concept-article | 1 |
| 43 | [Tracing Instructor](<instructor.md>) | concept-article | 1 |
| 44 | [Tracing LangChain](<langchain.md>) | concept-article | 1 |
| 45 | [Export Langfuse traces to Azure Databricks](<langfuse.md>) | concept-article | 1 |
| 46 | [Tracing LangGraph](<langgraph.md>) | concept-article | 1 |
| 47 | [Tracing LiteLLM🚄](<litellm.md>) | concept-article | 1 |
| 48 | [Tracing Mistral](<mistral.md>) | concept-article | 1 |
| 49 | [Tracing Ollama](<ollama.md>) | concept-article | 1 |
| 50 | [Tracing OpenAI](<openai/_index.md>) | concept-article | 5 |
| 51 | [Tracing OpenAI Agents](<openai_agent.md>) | concept-article | 1 |
| 52 | [OpenTelemetry Export](<open_telemetry.md>) | concept-article | 1 |
| 53 | [Tracing PydanticAI](<pydantic_ai.md>) | concept-article | 1 |
| 54 | [Tracing Semantic Kernel](<semantic_kernel.md>) | concept-article | 1 |
| 55 | [Tracing Smolagents](<smolagents.md>) | concept-article | 1 |
| 56 | [Tracing Strands Agents SDK](<strands.md>) | concept-article | 1 |
| 57 | [Tracing OpenAI Swarm](<swarm.md>) | concept-article | 1 |
| 58 | [Tracing txtai](<txtai.md>) | concept-article | 1 |
| 59 | [Observe and find issues](<observe_with_traces.md>) | concept-article | 1 |
| 60 | [View traces in the Databricks MLflow UI](<ui_traces/_index.md>) | concept-article | 5 |
| 61 | [Custom judges](<custom_judge.md>) | concept-article | 1 |
| 62 | [Core concepts for agent observability](<core_concepts/_index.md>) | concept-article | 4 |
| 63 | [MLflow API Reference](<api_reference/_index.md>) | concept-article | 9 |
| 64 | [Transform unstructured data using AI Functions](<ai_functions/_index.md>) | concept-article | 4 |
| 65 | [Analyze customer reviews using AI Functions](<ai_functions_example.md>) | concept-article | 1 |
| 66 | [Document Intelligence powered by AI Functions](<idp_pipeline_tutorial/_index.md>) | concept-article | 3 |
| 67 | [Classify documents with 500+ labels](<classify_documents_labels_tutorial/_index.md>) | concept-article | 6 |
| 68 | [Intelligent document processing](<intelligent_document_processing.md>) | concept-article | 1 |
| 69 | [Use Information Extraction (legacy)](<key_info_extraction/_index.md>) | concept-article | 8 |
| 70 | [Legacy agent offerings](<legacy.md>) | concept-article | 1 |
| 71 | [Use Knowledge Assistant to create a high-quality chatbot over your documents](<knowledge_assistant/_index.md>) | concept-article | 9 |
| 72 | [Supervisor API (deprecated)](<supervisor_api/_index.md>) | concept-article | 8 |
| 73 | [Use Supervisor Agent to create a coordinated multi-agent system (legacy)](<multi_agent_supervisor/_index.md>) | concept-article | 8 |
| 74 | [Supervisor Agent long-running tasks](<multi_agent_supervisor_long_running_tasks.md>) | concept-article | 1 |
| 75 | [Productionize your Databricks Apps agent](<productionize_agent.md>) | concept-article | 1 |
| 76 | [Set up CI/CD for your Databricks Apps agent](<cicd_agent_app.md>) | concept-article | 1 |
| 77 | [Use Custom LLM to create an AI agent for text (legacy)](<custom_llm/_index.md>) | concept-article | 8 |
| 78 | [Chat with LLMs and prototype AI apps using AI Playground](<ai_playground.md>) | concept-article | 1 |
| 79 | [Agent Bricks quickstart](<quickstart.md>) | quickstart | 1 |
| 80 | [Tutorial: Add sessions and memory to an existing agent](<existing_agent_tutorial/_index.md>) | tutorial | 8 |
| 81 | [AI Search Python SDK example usage](<vector_search_python_sdk_example.md>) | tutorial | 1 |
| 82 | [AI Search external embedding model (OpenAI) example](<vector_search_external_embedding_model_exampl.md>) | tutorial | 1 |
| 83 | [AI Search foundational embedding model (GTE) example](<vector_search_foundation_embedding_model_gte.md>) | tutorial | 1 |
| 84 | [Register and serve an OSS embedding model](<embedding_with_oss_models.md>) | tutorial | 1 |
| 85 | [Use AI Search with an OAuth token](<vector_search_oauth_token.md>) | tutorial | 1 |
| 86 | [Connect an agent to Microsoft Teams](<teams_agent/_index.md>) | tutorial | 4 |
| 87 | [Develop code-based scorers](<custom_scorer_dev_workflow.md>) | tutorial | 1 |
| 88 | [Code-based scorer examples](<code_based_scorer_examples/_index.md>) | tutorial | 11 |
| 89 | [Optimize prompts tutorial](<prompt_optimization_quickstart.md>) | tutorial | 1 |
| 90 | [Optimize multiple prompts together](<multi_prompt_optimization.md>) | tutorial | 1 |
| 91 | [Optimize prompts using custom scorers](<custom_scorers_00cabb.md>) | tutorial | 1 |
| 92 | [Tutorial: Evaluate and improve an agent](<evaluate_app/_index.md>) | tutorial | 10 |
| 93 | [Create a custom judge using make_judge()](<create_custom_judge/_index.md>) | tutorial | 4 |
| 94 | [Tutorial: Enrich entities extracted from documents](<ai_enrich_tutorial.md>) | tutorial | 1 |
| 95 | [Run agents on Databricks Apps using the legacy agent server](<author_agent/_index.md>) | tutorial | 9 |
| 96 | [Get started with agents](<agent_quickstart.md>) | quickstart | 1 |
| 97 | [Author an agent and deploy it on Model Serving](<author_agent_model_serving/_index.md>) | tutorial | 6 |
| 98 | [Develop agents on Azure Databricks](<agents.md>) | landing-page | 1 |
| 99 | [Agent Bricks CLI](<agent_bricks_cli/_index.md>) | how-to | 6 |
| 100 | [Agent Bricks FAQ](<faq.md>) | faq | 1 |
| 101 | [Use MCP tools in a Python agent](<use_mcp_tools/_index.md>) | feature-guide | 4 |
| 102 | [Create agent tools using Unity Catalog functions](<create_custom_tool/_index.md>) | how-to | 5 |
| 103 | [Let agents run code](<code_interpreter_tools.md>) | feature-guide | 1 |
| 104 | [Call REST APIs directly from agent code](<rest_api_proxy.md>) | how-to | 1 |
| 105 | [Connect agents to structured data](<structured_retrieval_tools/_index.md>) | how-to | 4 |
| 106 | [Connect agents to unstructured data](<unstructured_retrieval_tools/_index.md>) | how-to | 7 |
| 107 | [Agent memory](<managed_memory/_index.md>) | how-to | 3 |
| 108 | [Agent sessions](<managed_sessions/_index.md>) | how-to | 3 |
| 109 | [Agent memory pipelines](<memory_pipelines/_index.md>) | how-to | 5 |
| 110 | [Create AI Search endpoints and indexes](<create_ai_search/_index.md>) | how-to | 5 |
| 111 | [Scale AI Search endpoint throughput with high QPS](<high_qps.md>) | how-to | 1 |
| 112 | [Query an AI Search index](<query_ai_search/_index.md>) | how-to | 12 |
| 113 | [AI Search filtering guide](<filtering_guide/_index.md>) | how-to | 2 |
| 114 | [AI Search example notebooks](<example_notebooks.md>) | how-to | 1 |
| 115 | [AI Search usage policies](<budget_policies.md>) | how-to | 1 |
| 116 | [AI Search cost management guide](<cost_management.md>) | best-practice | 1 |
| 117 | [Identify unused AI Search endpoints](<unused_endpoints.md>) | how-to | 1 |
| 118 | [AI Search performance guide](<best_practices/_index.md>) | best-practice | 6 |
| 119 | [Configure a load test for AI Search endpoints](<endpoint_load_test/_index.md>) | how-to | 11 |
| 120 | [AI Search retrieval quality guide](<retrieval_quality/_index.md>) | best-practice | 7 |
| 121 | [Evaluate AI Search retrieval quality](<retrieval_quality_eval/_index.md>) | how-to | 5 |
| 122 | [Finetune an AI Search reranker](<reranker_finetuning.md>) | how-to | 1 |
| 123 | [Use a custom embedding model with AI Search](<custom_embedding_model.md>) | how-to | 1 |
| 124 | [Databricks Sandbox quickstart](<sandbox_quickstart.md>) | how-to | 1 |
| 125 | [Query agents deployed on Azure Databricks](<query_llms/_index.md>) | how-to | 3 |
| 126 | [What is agent observability and quality?](<agent_observability_and_quality.md>) | landing-page | 1 |
| 127 | [Tracing overview](<overview.md>) | how-to | 1 |
| 128 | [Automatic tracing and integrations](<automatic_tracing/_index.md>) | how-to | 2 |
| 129 | [Manual and custom tracing](<manual_tracing/_index.md>) | how-to | 9 |
| 130 | [Enrich traces: tags, context, and feedback](<enrich_traces/_index.md>) | how-to | 4 |
| 131 | [Store OpenTelemetry traces in Unity Catalog](<trace_unity_catalog/_index.md>) | how-to | 5 |
| 132 | [Migrate existing traces to Unity Catalog](<migrate_to_uc/_index.md>) | upgrade-and-migration-article | 2 |
| 133 | [Govern and redact traces in Unity Catalog](<govern_redact/_index.md>) | how-to | 13 |
| 134 | [Export MLflow traces to OpenTelemetry](<otel_export.md>) | how-to | 1 |
| 135 | [Agent observability and quality FAQ](<faq_875173.md>) | faq | 1 |
| 136 | [Programmatic access to traces](<query_via_sdk/_index.md>) | how-to | 9 |
| 137 | [Build a custom trace view](<custom_trace_view.md>) | how-to | 1 |
| 138 | [Label traces as a developer](<dev_annotations/_index.md>) | how-to | 2 |
| 139 | [Enable experts and collaborators to label traces](<label_existing_traces/_index.md>) | how-to | 8 |
| 140 | [Building MLflow evaluation datasets](<build_eval_dataset/_index.md>) | how-to | 4 |
| 141 | [Synthesize evaluation sets](<synthesize_evaluation_set/_index.md>) | how-to | 4 |
| 142 | [Create and manage labeling schemas](<labeling_schemas/_index.md>) | how-to | 5 |
| 143 | [Create and manage labeling sessions](<labeling_sessions/_index.md>) | how-to | 8 |
| 144 | [Collect structured human feedback with review queues](<review_queues/_index.md>) | how-to | 4 |
| 145 | [Test an agent with the Chat UI](<live_app_testing.md>) | how-to | 1 |
| 146 | [DeepEval scorers](<deep_eval/_index.md>) | how-to | 3 |
| 147 | [Guardrails AI scorers](<guardrails.md>) | how-to | 1 |
| 148 | [Arize Phoenix scorers](<phoenix.md>) | how-to | 1 |
| 149 | [RAGAS scorers](<ragas/_index.md>) | how-to | 3 |
| 150 | [TruLens scorers](<trulens.md>) | how-to | 1 |
| 151 | [Evaluate your agent](<eval_harness/_index.md>) | how-to | 6 |
| 152 | [Evaluate conversations](<evaluate_conversations/_index.md>) | how-to | 5 |
| 153 | [Conversation simulation](<conversation_simulation/_index.md>) | how-to | 6 |
| 154 | [Align LLM judges with human feedback](<align_judges/_index.md>) | how-to | 6 |
| 155 | [Create and edit prompts](<create_and_edit_prompts/_index.md>) | how-to | 3 |
| 156 | [Use prompts in deployed applications](<use_prompts_in_deployed_apps.md>) | how-to | 1 |
| 157 | [Evaluate and compare prompt versions](<evaluate_prompts/_index.md>) | how-to | 6 |
| 158 | [Track prompt versions alongside application versions](<track_prompts_app_versions/_index.md>) | how-to | 5 |
| 159 | [Set up production monitoring](<production_monitoring/_index.md>) | how-to | 5 |
| 160 | [Manage production scorers](<manage_production_scorers/_index.md>) | how-to | 3 |
| 161 | [Backfill historical traces with scorers](<backfill_scorers.md>) | how-to | 1 |
| 162 | [Configure a serverless budget policy for an MLflow experiment](<serverless_budget_policy.md>) | how-to | 1 |
| 163 | [Agent observability recipes](<recipes.md>) | landing-page | 1 |
| 164 | [MLflow MCP server](<mlflow_mcp.md>) | feature-guide | 1 |
| 165 | [Create a guidelines LLM judge](<guidelines/_index.md>) | how-to | 7 |
| 166 | [Set up a coding agent](<set_up_coding_agent.md>) | how-to | 1 |
| 167 | [Set up the MLflow MCP server](<set_up_mcp_server.md>) | how-to | 1 |
| 168 | [Use Genie Code for intelligent document processing](<genie_code_document_processing.md>) | how-to | 1 |
| 169 | [Use ai_query](<ai_query/_index.md>) | how-to | 4 |
| 170 | [AI Functions Unity Catalog permissions](<ai_functions_uc_permissions.md>) | feature-guide | 1 |
| 171 | [Document Parsing](<document_parsing.md>) | how-to | 1 |
| 172 | [Information Extraction](<info_extraction/_index.md>) | how-to | 3 |
| 173 | [Classification](<classification.md>) | how-to | 1 |
| 174 | [Build a custom agent using the Supervisor API (deprecated)](<supervisor_api_app.md>) | how-to | 1 |
| 175 | [Build a multi-agent system on Databricks Apps](<multi_agent_apps.md>) | how-to | 1 |
| 176 | [Load test your Databricks Apps agent](<load_test_agent_app/_index.md>) | how-to | 4 |
| 177 | [Non-conversational AI agents using MLflow](<non_conversational_agents/_index.md>) | how-to | 10 |
| 178 | [Authentication for agents](<agent_authentication/_index.md>) | how-to | 5 |
| 179 | [Debug a custom code agent](<debug_agent/_index.md>) | troubleshooting | 7 |
| 180 | [Migrate an agent from Model Serving to Databricks Apps](<migrate_agent_to_apps/_index.md>) | upgrade-and-migration-article | 2 |
| 181 | [Build and share a chat UI with Databricks Apps](<chat_app.md>) | how-to | 1 |
| 182 | [Log and register agents (Model Serving)](<log_agent/_index.md>) | how-to | 4 |
| 183 | [Deploy an agent for AI applications (Model Serving)](<deploy_agent/_index.md>) | how-to | 5 |
| 184 | [Agent inference tables: Request and assessment logs (deprecated)](<request_assessment_logs/_index.md>) | how-to | 2 |
| 185 | [Feedback model (deprecated)](<feedback_model.md>) | feature-guide | 1 |
| 186 | [Authentication for agents (Model Serving)](<agent_authentication_model_serving/_index.md>) | how-to | 5 |
| 187 | [Use Genie in multi-agent systems (Model Serving)](<multi_agent_genie.md>) | how-to | 1 |
| 188 | [Agent memory (Model Serving)](<stateful_agents_model_serving/_index.md>) | feature-guide | 3 |
| 189 | [Legacy input and output agent schema (Model Serving)](<agent_legacy_schema/_index.md>) | how-to | 2 |
| 190 | [Managed agent memory (legacy)](<managed_memory_stores/_index.md>) | how-to | 4 |
| 191 | [Self-managed agent memory (Lakebase)](<self_managed_memory.md>) | how-to | 1 |
| 192 | [Evaluation dataset reference](<eval_datasets/_index.md>) | reference | 3 |
| 193 | [Code-based scorer reference](<custom_scorer_reference/_index.md>) | reference | 7 |
| 194 | [MLflow evaluation examples for GenAI](<eval_examples/_index.md>) | reference | 2 |
| 195 | [Prompt Registry examples](<examples.md>) | reference | 1 |
| 196 | [Memory API reference (legacy)](<memory_store_api/_index.md>) | reference | 3 |
