---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/19_Authentication_using_Microsoft_Ent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Authentication using Microsoft Entra ID tokens

[← Troubleshooting](<18_Troubleshooting.md>) · [Limitations →](<20_Limitations.md>) · section 19/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The following information applies to Databricks Connect versions 7.3.5 through 12.2.x only.

Databricks Connect for Databricks Runtime 13.3 LTS and above currently does not support Microsoft Entra ID tokens.

When you use Databricks Connect versions 7.3.5 through 12.2.x, you can authenticate by using a Microsoft Entra ID token instead of a personal access token. Microsoft Entra ID tokens have a limited lifetime. When the Microsoft Entra ID token expires, Databricks Connect fails with an `Invalid Token` error.

For Databricks Connect versions 7.3.5 through 12.2.x, you can provide the Microsoft Entra ID token in your running Databricks Connect application. Your application needs to obtain the new access token, and set it to the `spark.databricks.service.token` SQL config key.

### Python

```python
spark.conf.set("spark.databricks.service.token", new_aad_token)
```

### Scala

```scala
spark.conf.set("spark.databricks.service.token", newAADToken)
```

After you update the token, the application can continue to use the same `SparkSession` and any objects and state that are created in the context of the session. To avoid intermittent errors, Databricks recommends that you provide a new token before the old token expires.

You can extend the lifetime of the Microsoft Entra ID token to persist during the execution of your application. To do that, attach a [TokenLifetimePolicy](https://learn.microsoft.com/en-us/azure/active-directory/develop/active-directory-configurable-token-lifetimes) with an appropriately long lifetime to the Microsoft Entra ID authorization application that you used to acquire the access token.

Note

Microsoft Entra ID passthrough uses two tokens: the Microsoft Entra ID access token that was previously described that you configure in Databricks Connect versions 7.3.5 through 12.2.x, and the ADLS passthrough token for the specific resource that Databricks generates while Databricks processes the request. You cannot extend the lifetime of ADLS passthrough tokens by using Microsoft Entra ID token lifetime policies. If you send a command to the cluster that takes longer than an hour, it will fail if the command accesses an ADLS resource after the one hour mark.
