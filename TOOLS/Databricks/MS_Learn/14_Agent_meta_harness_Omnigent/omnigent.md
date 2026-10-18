---
id: "TOOLS/Databricks/MS_Learn/14_Agent_meta_harness_Omnigent/omnigent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/14_Agent_meta_harness_Omnigent"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/omnigent/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Omnigent on Databricks

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/omnigent/)

<!-- explainer:start -->
> **From Microsoft Learn** - Omnigent on Databricks is a managed meta-harness for composing, governing, and collaborating on agents on top of harnesses like Claude Code and Codex.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/omnigent/](https://learn.microsoft.com/en-us/azure/databricks/omnigent/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Omnigent is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). For the open-source documentation, see the [Omnigent documentation](https://omnigent.ai/).

Omnigent provides a common layer over Claude Code, Codex, Cursor, Pi, and the agents you write yourself: swap or combine harnesses without rewriting, keep them in check with policies and sandboxing, and collaborate in real time on the same live session, from any device. Define an agent in a short YAML file, then swap one line to change its harness or model while your tools, prompts, skills, and policies stay the same.



Azure Databricks provides a fully managed version of Omnigent, including:

- A Azure Databricks-operated Omnigent server that integrates with your workspace's identity provider.
- Model access through the [Foundation Model APIs](<../12_Unity_Gateway/foundation_model_apis.md>) and [Unity Gateway](<../12_Unity_Gateway/unity_gateway.md>).

Omnigent is an open source project. For complete documentation, including concepts, harnesses, custom agents, interfaces, policies, and sandboxes, see the [Omnigent documentation](https://omnigent.ai/).

## Get started

To set up Omnigent against your workspace and launch your first agent, see the [Omnigent quickstart](<quickstart.md>).

## Availability

- Omnigent requires the **Omnigent** preview enabled for your workspace. See [Manage workspace-level previews](<../25_Administration/manage_previews.md#workspace>).
- Omnigent requires a workspace in a region that supports Unity Gateway. See [Databricks feature availability by region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).

## Limitations

- Omnigent on Azure Databricks supports the [built-in contextual policies](https://omnigent.ai/docs/policies/builtin) and [custom policies](https://omnigent.ai/docs/policies/custom) written in Common Expression Language (CEL). Custom Python policies are not supported.
