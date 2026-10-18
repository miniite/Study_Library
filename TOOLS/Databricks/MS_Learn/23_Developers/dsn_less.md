---
id: "TOOLS/Databricks/MS_Learn/23_Developers/dsn_less"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn-less"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an ODBC DSN-less connection string for the Databricks ODBC Driver

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn-less)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create an ODBC Data Source Name (DSN)-less connection string for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn-less](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn-less); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to create an ODBC Data Source Name (DSN)-less connection string for the [Databricks ODBC Driver](<odbc.md>).

To create an ODBC DSN-less connection string, construct the string in the following format. Line breaks have been added for readability. The string must not contain these line breaks:

```
Driver=<path-to-driver>;
Host=<server-hostname>;
Port=443;
HTTPPath=<http-path>;
SSL=1;
ThriftTransport=2;
<setting1>=<value1>;
<setting2>=<value2>;
<settingN>=<valueN>
```

- To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<download.md>).
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<compute.md>).
- `<setting>=<value>` is one or more pairs of [authentication settings](<authentication_fdbf89/_index.md>) and any special or advanced [driver capability settings](<capability.md>).

## Next steps

To use your DSN-less connection string with your target app, tool, client, SDK, or API, see [Technology partners](<../24_Technology_partners/integrations.md>) or your provider's documentation.
