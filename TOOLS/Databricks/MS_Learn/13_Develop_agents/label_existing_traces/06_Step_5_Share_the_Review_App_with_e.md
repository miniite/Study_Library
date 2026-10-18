---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/06_Step_5_Share_the_Review_App_with_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - Step 5: Share the Review App with experts

[← Step 4: Generate traces and add to the labeling session](<05_Step_4_Generate_traces_and_add_to.md>) · [Step 6: View and use collected labels →](<07_Step_6_View_and_use_collected_labe.md>) · section 6/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your labeling session is populated with traces, you can share its URL with your domain experts. They can use this URL to access the Review App, view the traces assigned to them (or select from unassigned ones), and provide feedback using the labeling schemas you configured.

Important

Your domain experts must be provisioned in your Azure Databricks account, have the **Workspace access** and **Databricks SQL access** entitlements, and have `CAN_EDIT` permission on the MLflow experiment. See the [Prerequisites](#prerequisites) section for details.

### Customize the Review App UI (optional)

For use cases that require custom trace visualization, tailored labeling interfaces, or specific workflows, deploy a customizable Review App template. This open-source template uses the same MLflow backend APIs and data model (labeling sessions, schemas, and assessments) while giving you full control over the frontend experience. Customization options include:

- Specialized trace renderers for your agent types
- Custom labeling interface layouts and interactions
- Domain-specific visualizations
- Control what trace information is displayed to reviewers

The template repository includes command-line tools for programmatic setup or an AI assistant (Claude Code) for interactive customization: [GitHub - custom-mlflow-review-app](https://github.com/databricks-solutions/custom-mlflow-review-app). The customized Review App deploys as a [Azure Databricks App](<../../19_Apps/databricks_apps.md>) and integrates directly with your existing MLflow experiments and labeling sessions. See the template repository documentation for complete customization and deployment instructions.

![The Custom Review App default UI](<../../_media/custom_review_app_45ca40_3eed99.png>)

Note

The customizable template is ideal for teams that need custom trace visualization, evaluation workflows, or specific UI requirements beyond the standard Review App interface. For standard evaluation workflows, the built-in Review App provides a production-ready solution without additional setup.
