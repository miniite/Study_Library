---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/genie/02_Configure_a_Genie_Agent_for_threat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Investigate with Genie - Configure a Genie Agent for threat intel

[← Triage alerts with Genie](<01_Triage_alerts_with_Genie.md>) · [Genie Code example prompts →](<03_Genie_Code_example_prompts.md>) · section 2/3 of [Investigate with Genie](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use Databricks Genie with Lakewatch to triage security alerts, write detection logic, and investigate threats in natural language.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Genie Research Agent (RA) analyzes threat intelligence feeds and surfaces potential threats from your security data. This section walks through configuring a Genie Agent for Lakewatch threat-intel workflows.

### Prerequisites

- Parsed tables ingested and available in your catalog
- A threat intel feed loaded into Databricks (for example, a TAXII/STIX feed mapped to a table)
- Research Agent enabled for your workspace

### Step 1: Create a Genie Agent with your security data

[Create a Genie Agent](<../../11_Genie/set_up/_index.md>) and connect the data you want Genie to query:

- All relevant parsed tables
- System tables like `signals` and `operational_alerts`
- Your threat intel table

Note

A Genie Agent supports a maximum of 30 tables. For larger environments, create topic-specific agents (for example, "Endpoint RA").

### Step 2: Turn on the Research Agent

In your new Genie Agent, switch the query mode from **Chat** to **Research Agent**. This enables Genie to perform multi-step analysis across your data rather than answering single questions.

### Step 3: Add instructions

Good instructions help Genie understand your data model and where to look when answering questions. Go to **Configure > Instructions > Text** and add context covering the following areas.

**General guidance:**

- Focus queries on parsed tables unless the user explicitly asks about raw data.
- Lakewatch uses Apache Spark for running detection rules on a fixed schedule.

**Core terminology:**

- **Signal:** An alert generated when a detection rule matches its conditions.
- **Entity:** Users, hosts, applications, or network devices.
- **Asset:** Protected resources tracked for security status.
- **Detection rule:** A saved SQL query that searches event data for specific patterns.
- **Datasource:** A data pipeline that ingests security data from external sources (for example, AWS CloudTrail, Akamai WAF), existing Unity Catalog tables, or Lakeflow Connect connectors.

**Schema context:**

- Parsed tables carry your declared fields plus Lakewatch-managed columns (`lw_id`, `lw_meta`, `lw_observables`).
- Severity levels: 1=Informational, 2=Low, 3=Medium, 4=High, 5=Critical, 6=Fatal.

**Threat intel feed context:**

- The `mitre_enterprise_attack_gold` table contains recent threat feeds. Users can use this table to understand threats they should be considering.

Tip

Explicitly naming the threat intel table in your instructions is important. Without this context, Genie might answer threat questions using other tables (like signals) rather than your intel feed.

### Step 4: Query for threats

Once your agent is configured, ask Genie questions about your threat landscape.

If Genie doesn't reference your threat intel table automatically, either:

- Explicitly name the table in your question: *"Using the mitre\_enterprise\_attack\_gold table, what threats should I be concerned about?"*
- Add instructions pointing Genie to the table for threat-related queries (see Step 3).

#### Example queries

| Query | What Genie returns |
| --- | --- |
| "What threats should I be concerned about?" | Summary of active threats, pulling from signals |
| "Using the mitre\_enterprise\_attack\_gold table, what threats should I be concerned about?" | Analysis of MITRE ATT&CK techniques, threat actor groups, and malware families from your intel feed |
| "Are there any new threats I should be considering or looking for?" | Recently updated attack patterns, emerging malware families, and active campaigns |
| "Find detection coverage gaps for command and control tactics." | Gap analysis across MITRE ATT&CK tactics |
| "Can you review all activity from IP 5.161.151.88?" | Investigation summary for a specific entity |
| "Walk me through what happened with the corporate S3 bucket defacement." | Phased attack summary with next steps |

### Troubleshooting

**Genie isn't using the threat intel table**

Add explicit instructions in the Genie Agent configuration pointing to the table name and its purpose. Genie defaults to whichever table seems most relevant to the question. Without a hint, it might use signals instead.

**The threat intel feed isn't in Databricks**

The feed must be ingested and structured as a table before Genie can query it. A liquid clustered table mapping 1:1 to your TAXII file fields is the recommended approach.

### Tips for best results

- **Be specific in your prompts.** Naming the table directly improves relevance.
- **Use instructions to reduce friction.** Once the threat intel table is documented in Genie's instructions, analysts can ask natural language questions without specifying table names.
- **Iterate on instructions.** If Genie consistently pulls from the wrong source, refine your instructions to be more explicit about which table to use for which type of question.
- For more on creating and tuning agents, see [Create and manage a Genie Agent](<../../11_Genie/set_up/_index.md>).
