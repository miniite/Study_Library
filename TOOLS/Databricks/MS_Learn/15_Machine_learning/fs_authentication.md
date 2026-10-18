---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/fs_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/fs-authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for working with third-party online stores

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/fs-authentication)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure read and write authentication for publishing to and looking up features from third-party online stores.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/fs-authentication](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/fs-authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Publishing feature tables to a third-party online store requires write authentication, and looking up features requires read authentication. Configure both using an instance profile or Databricks secrets, as described in the following sections.

## Authentication for publishing feature tables to third-party online stores

To publish feature tables to an third-party online store, you must provide write authentication.

Databricks recommends that you store credentials in Databricks secrets, and then refer to them using a `write_secret_prefix` when publishing. Follow the instructions in [Use Databricks secrets](#provide-online-store-credentials-using-databricks-secrets)

## Authentication for looking up features from third-party online stores with served MLflow models

To enable Databricks-hosted MLflow models to connect to third-party online stores and look up feature values, you must provide read authentication.

Databricks recommends that you store credentials in Databricks secrets, and then refer to them using a `read_secret_prefix` when publishing. Follow the instructions in [Use Databricks secrets](#provide-online-store-credentials-using-databricks-secrets)

### Provide read credentials using Databricks secrets

Follow the instructions in [Use Databricks secrets](#provide-online-store-credentials-using-databricks-secrets).

## Use Databricks secrets for read and write authentication.

This section shows the steps to follow to set up authentication with Databricks secrets. For code examples illustrating how to use these secrets, see [Publish features to a third-party online store](<publish_features.md>).

1. [Create two secret scopes](<../26_Security_compliance/secrets/_index.md>) that contain credentials for the online store: one for read-only access (shown here as `<read-scope>`) and one for read-write access (shown here as `<write-scope>`). Alternatively, you can reuse existing secret scopes.
2. Pick a unique name for the target online store, shown here as `<prefix>`.

   For Cosmos DB (works with any version of Feature Engineering client, and Feature Store client v0.5.0 and above), create the following secrets:

   - Authorization key (account primary or secondary key) with read-only access to the target online store: `databricks secrets put-secret <read-scope> <prefix>-authorization-key`
   - Authorization key (account primary or secondary key) with read-write access to the target online store: `databricks secrets put-secret <write-scope> <prefix>-authorization-key`

   For SQL stores, create the following secrets:

   - User with read-only access to the target online store: `databricks secrets put-secret <read-scope> <prefix>-user`
   - Password for user with read-only access to the target online store: `databricks secrets put-secret <read-scope> <prefix>-password`
   - User with read-write access to the target online store: `databricks secrets put-secret <write-scope> <prefix>-user`
   - Password for user with read-write access to the target online store: `databricks secrets put-secret <write-scope> <prefix>-password`

Note

There is a limit on the number of secret scopes per workspace. To avoid hitting this limit, you can [define and share](<../26_Security_compliance/secrets/_index.md>) a single secret scope for accessing all online stores.
