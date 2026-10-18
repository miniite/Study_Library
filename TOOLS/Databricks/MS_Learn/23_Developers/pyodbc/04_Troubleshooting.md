---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pyodbc/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Python and pyodbc to Azure Databricks - Troubleshooting

[← Using a DSN-less connection](<03_Using_a_DSN_less_connection.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect Python and pyodbc to Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to connect to data in Azure Databricks from your local Python code by using the pyodbc open source module.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section addresses common issues when using `pyodbc` with Databricks.

### Unicode decode error

**Issue**: You receive an error message similar to the following:

```
<class 'pyodbc.Error'> returned a result with an error set
Traceback (most recent call last):
File "/Users/user/.pyenv/versions/3.7.5/lib/python3.7/encodings/utf_16_le.py", line 16, in decode
return codecs.utf_16_le_decode(input, errors, True)
UnicodeDecodeError: 'utf-16-le' codec can't decode bytes in position 2112-2113: illegal UTF-16 surrogate
```

**Cause**: An issue exists in `pyodbc` version 4.0.31 or below that could manifest with such symptoms when running queries that return columns with long names or a long error message. The issue has been fixed by a newer version of `pyodbc`.

**Solution**: Upgrade your installation of `pyodbc` to version 4.0.32 or above.

### General troubleshooting

See [Issues](https://github.com/mkleehammer/pyodbc/issues) in the [mkleehammer/pyodbc](https://github.com/mkleehammer/pyodbc) repository on GitHub.
