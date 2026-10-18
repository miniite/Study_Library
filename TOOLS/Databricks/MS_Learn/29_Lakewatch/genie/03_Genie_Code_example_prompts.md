---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/genie/03_Genie_Code_example_prompts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Investigate with Genie - Genie Code example prompts

[← Configure a Genie Agent for threat intel](<02_Configure_a_Genie_Agent_for_threat.md>) · [overview ↑](<_index.md>) · section 3/3 of [Investigate with Genie](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use Databricks Genie with Lakewatch to triage security alerts, write detection logic, and investigate threats in natural language.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/genie/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code can help you write SQL queries, build detection rules, explore datasources, and more. The example prompts below are organized by use case.

Tip

To triage a security alert with Genie step by step, see [Triage alerts with Genie](#triage-alerts-with-genie).

### General

Show general prompts

**SQL queries**

- "Execute this SQL query: SELECT \* FROM my\_table LIMIT 10"
- "Run a query to count rows in the authentication table"
- "Show me the schema of this table"
- "Query the last hour of network traffic data"

**Table discovery and schema**

- "Search for all tables with 'user' in the name"
- "Find tables in the security catalog"
- "What columns does the http\_activity table have?"
- "Show me data types for all fields in this table"
- "List all available catalogs and schemas"

**Asset search**

- "Find Unity Catalog volumes with sensitive data"
- "Search for dashboards related to security monitoring"
- "Locate notebooks that query authentication logs"

**Documentation search**

- "Search documentation for Spark SQL date functions"
- "How do I use window functions in Databricks?"
- "Find documentation about Delta Lake time travel"

### Detection

Use these prompts when building and managing [detection rules](<../detections.md>).

Show detection prompts

**Describe what you want to detect**

- "I want to detect data exfiltration from our network"
- "Create a rule to find users accessing sensitive files they shouldn't"

**Discover data sources**

- "What tables contain authentication events?"
- "Show me sample data from the network\_activity table"
- "What fields are available in the authentication table?"

**Write detection SQL**

Different detection logic types:

- "Write SQL to detect IPs with more than 100 failed logins in an hour" (threshold)
- "Detect users with unusual login counts compared to their baseline" (anomaly)
- "Detect when a user logs into a host for the first time" (first-time-seen)
- "Detect users logging in from multiple countries within 2 hours" (geo-anomaly)
- "Detect database queries running after midnight" (time-based)

Modify existing queries:

- "Add a filter to exclude service accounts"
- "Increase the threshold to reduce noise"
- "Combine this with after-hours filtering"

**Test and debug queries**

- "Run this detection query and show me the results"
- "The query returns no results, help me debug"
- "This query is too slow, help me optimize it"
- "This generates too many false positives, how can I tune it?"

**Map to MITRE ATT&CK**

- "What MITRE techniques apply to brute force attacks?"
- "Map this detection to the appropriate tactics and techniques"
- "Show me details about technique T1078"

**Define signal output**

- "Write a summary template for this alert"
- "What context fields should I include?"
- "Show me what the alert looks like with sample data"

**Set up scheduling and compute**

- "Configure this to run every 15 minutes"
- "Set up a daily compliance check at 2 AM"
- "Run this only during business hours to save costs"
- "Should I use automatic or dedicated compute?"

**Work with existing rules**

- "Show me the configuration for the 'Brute Force Login' rule"
- "List all detection rules in this workspace"
- "Modify the threshold in the existing rule"

**Learn about detection concepts**

- "Explain how threshold detection works"
- "What's the difference between anomaly and threshold detection?"
- "What are the cost implications of different schedules?"

**Build multi-step workflows**

- "Build a complete brute force detection from scratch"
- "Create a correlation between failed logins and privilege escalation"

**Troubleshoot detections**

- "Why isn't this detection triggering?"
- "Validate all field names exist in the schema"
- "The baseline is wrong, how do I rebuild it?"

### Query

Use these prompts on the [query page](<../queries.md>).

Show query prompts

**Explore data**

- "How many rows are in the raw table of datasource Okta?"
- "Show me the parsed table schema for AWS CloudTrail"
- "Compare row counts between the raw and parsed tables for datasource crowdstrike\_events"
- "Show me the last 10 events from the Crowdstrike parsed table"

**Refine results**

- "Filter these results to only show events from the U.S."
- "Add a column that calculates risk score"
- "Remove rows where status is 'test'"
- "Group these results by user and count events"
- "Sort by the timestamp column descending"

**Optimize queries**

- "This query is taking forever. How can I speed it up?"
- "It returned 5 million rows. How do I reduce that?"
- "Is this query efficient?"
- "How can I optimize this JOIN?"
- "Help me fix the query error"

**Interpret results**

- "What do these results tell me?"
- "Are there any patterns in this data?"
- "Summarize what I'm looking at"
- "What should I investigate based on this?"

### Datasource

Use these prompts when configuring and managing [datasources](<../datasources/_index.md>).

Show datasource prompts

**Assess data quality**

- "Show me a summary of my data quality"
- "Are there any columns with mostly null values?"
- "What's the distribution of values in the 'event\_type' column?"
- "Analyze the raw schema and show me what columns exist"
- "Which columns have JSON data that needs extraction?"

**Diagnose errors**

- "Why did my datasource preview fail?"
- "The preview returned an error, help me debug"
- "I'm getting 'column does not exist' error, what's wrong?"

**Extract JSON fields**

- "Flatten the 'user' JSON object into separate columns"
- "Extract fields from the 'metadata' JSON column"
- "Preserve the original JSON column after extraction"
- "Add a prefix to extracted JSON fields"

**Transform fields**

- "Add a new field called 'is\_admin' that's true when role contains 'admin'"
- "Rename the 'userId' column to 'user\_id'"
- "Cast the 'timestamp' field to proper TIMESTAMP type"
- "Create a computed field for user full name from first and last name"

**Filter data**

- "Filter out internal IP addresses"
- "Only include records where status is 'success'"
- "Exclude records with null values in the 'user\_id' field"

**Join and enrich data**

- "Join with our user directory to enrich with department info"
- "Add IP reputation data from an external reference table"
- "How do I configure a join with another Unity Catalog table?"

**Create and modify tables**

- "Create a new parsed table for only authentication events"
- "Split the raw data into separate tables by event\_type"
- "Add a custom table with specific fields only"
- "Modify the existing 'security\_events' table to add a new field"

**Configure column preservation**

- "Preserve all unreferenced columns from the raw table"
- "Embed unreferenced columns into a single column"
- "Omit columns that aren't explicitly mapped"

**Validate and preview**

- "Validate this field expression before I apply it"
- "Preview the transformation results"
- "Show me sample data after applying these changes"

**Get recommendations**

- "My data looks messy, what transformations do you recommend?"
- "Are there any data quality issues I should address?"
- "What's the best way to handle this high null rate column?"

**Understand configuration options**

- "Explain the difference between addTables and modifyTables"
- "What does 'unreferencedColumns.preserve' do?"
- "How do static joins work in enrichments?"

## Additional resources

- [Alerts](<../alerts.md>)
- [Signals](<../signals.md>)
- [Detection rules](<../detections.md>)
- [Genie Agents](<../../11_Genie/genie_agents.md>)
- [Genie Code](<../../11_Genie/genie_code.md>)
