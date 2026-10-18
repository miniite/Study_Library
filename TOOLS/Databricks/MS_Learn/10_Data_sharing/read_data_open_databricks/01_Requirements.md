---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open_databricks/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import a provider and read shared data in Azure Databricks - Requirements

[← overview](<_index.md>) · [Import a provider and query shared data →](<02_Import_a_provider_and_query_shared.md>) · section 1/3 of [Import a provider and read shared data in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Import an open provider into Databricks and read its shared tables in Catalog Explorer or a Python notebook.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A member of your team must download the credential file that the data provider shares and use a secure channel to share that file or file location with you. See [Get access in the Open-to-Databricks model](<../recipient/_index.md>).

Note

The storage bucket and credential capabilities (scope, expiration, read vs. read/write) are determined by the provider. If the provider is a Azure Databricks provider, mounting an open share in a Secure Egress Gateway (SEG) workspace automatically allowlists the provider's bucket for outbound access. For non-Databricks open providers, the bucket is not automatically allowlisted. Verify the provider before mounting.

Verify that when an open provider shares tables using credential vending (directory-based access), those tables are backed by cloud storage that uses one of the following supported schemes: `s3`, `s3a`, `s3n`, `abfss`, `wasbs`, `gs`, or `r2`. Tables backed by storage using an unsupported scheme (for example, the unencrypted `wasb` scheme) can't be read through credential vending.
