---
id: "TOOLS/Databricks/MS_Learn/19_Apps/horizontal_scaling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/horizontal-scaling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Horizontal scaling for Databricks apps

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/horizontal-scaling)

<!-- explainer:start -->
> **From Microsoft Learn** - Run a Databricks app across multiple instances for higher availability, concurrency, and apps that keep per-user session state.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/horizontal-scaling](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/horizontal-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to run a Databricks app across multiple instances behind a single app URL for higher availability and concurrency.

Horizontal scaling distributes requests across instances, so a single instance failure or restart doesn't take the app offline. Compute cost scales linearly with the number of instances.

Additional benefits include:

- **Session affinity**: Every request from the same user routes to the same instance on a best-effort basis, so an app can keep short-lived per-user data (for example, an in-memory cache) on that instance. Also known as sticky sessions. See [Session affinity](#session-affinity).
- **Zero-downtime deployments**: Azure Databricks rolls a new deployment out to a build instance first, and only updates the remaining instances after that build instance succeeds. The existing instances continue to serve traffic throughout.
- **Stable build caches**: Azure Databricks preserves deployment artifacts across compute updates (for example, when you change instance size or count), so the app doesn't require a full rebuild.

## Create a horizontally scaled app

To create an app with horizontal scaling enabled:

1. In your Azure Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. Click **+ Create app**, then click **Create a custom app**.
3. Enter a name and configure the app as described in [Create a custom Databricks app](<create_custom_app.md>).
4. In the **Configure** step, select **Enable horizontal scaling**.
5. Specify the **Number of instances** (1–5). Azure Databricks recommends at least 2 instances for availability.
6. Click **Create app**.

Enabling horizontal scaling for one app doesn't affect any other apps in the workspace.

Newly created horizontally scaled apps don't include the pre-installed Python libraries. Declare all dependencies in `requirements.txt` or `pyproject.toml`. See [Manage dependencies for a Databricks app](<dependencies/_index.md>).

## Convert a standard app to use horizontal scaling

Convert an existing standard app to a horizontally scaled app from the **Settings** tab. Conversion introduces no downtime. Your existing standard app keeps serving traffic until the new horizontally scaled deployment passes health checks, at which point Azure Databricks cuts traffic over.

Conversion is reversible. You can convert a horizontally scaled app back to a standard app from the same **Settings** tab.

### Conversion behavior

The following behavior applies at conversion time:

- The instance count is set to **1**. After conversion, you can change the count (up to 5). See [Manage the instance count](#manage).
- The converted app keeps using the pre-installed Python libraries so existing dependencies continue to work. To run on a clean base OS image instead, opt out after conversion. See [Opt out of pre-installed Python libraries for Databricks apps](<preinstalled_libraries.md>).

### Test the conversion

Conversion changes your app's runtime image and scaling model. Before converting a production app, validate the change on a duplicate:

1. Create a duplicate of the standard app you want to convert.
2. Convert the duplicate using the following steps.
3. Verify the app works as expected on the converted duplicate. Check logs, traffic, and any session-affinity behavior.
4. Convert the production app after validation.

### Convert a standard app

To convert a standard app to horizontally scaled:

1. In your Azure Databricks workspace, click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
2. Click the name of the app you want to convert.
3. Click the **Settings** tab.
4. Under **Compute**, select **Enable horizontal scaling**. Azure Databricks sets the instance count to **1**, which is required at conversion time.
5. Click **Save**.

Azure Databricks spins up new horizontally scaled compute and then redeploys your app onto it. Total time depends on your app's build duration. The existing app keeps serving traffic throughout.

After conversion finishes, you can [scale up](#manage) or [opt out of pre-installed libraries](<preinstalled_libraries.md>).

## Manage the instance count

To change the number of instances for a horizontally scaled app:

1. On the app details page, click **Edit**.
2. In the **Configure** step, update the **Number of instances**.
3. Click **Save**.

The app continues to serve traffic while Azure Databricks applies the change.

## Session affinity

Session affinity routes every request from the same user to the same instance whenever possible. An app can use this routing to keep short-lived per-user data (for example, an in-memory cache or temporary files on the local filesystem) on the instance that handles that user's session. Session affinity is also known as sticky sessions.

Session affinity is best-effort. Don't store anything in instance-local state that you can't reconstruct or fetch from a durable store. Persist any data that must outlive a session in a durable store such as Unity Catalog tables.

You can also persist data with [Lakebase](<lakebase.md>).

### Browser-based apps

Session affinity works automatically for browser-based apps. The first request from a browser routes to a randomly selected instance, which sets the `__Host-databricks-app-router` cookie. Subsequent requests with that cookie route to the same instance. Azure Databricks removes this routing cookie before forwarding the request to the app.

### API clients

To route API clients to the same instance, include the `X-Routing-Key` header in every request and set it to a stable value such as a randomly generated UUID. All requests with the same header value route to the same instance.

If a request includes both the `X-Routing-Key` header and the `__Host-databricks-app-router` cookie, the header takes precedence. Azure Databricks forwards the `X-Routing-Key` header to the app.

```bash
curl -X GET https://<your-app>.aws.databricksapps.com/api/endpoint \
  -H "Authorization: Bearer YOUR_BEARER_TOKEN" \
  -H "X-Routing-Key: f8822466-3b1e-423a-988b-54c9e639c250"
```

### Session reassignment

Sessions can move to a different instance in the following cases:

- An instance becomes unavailable (for example, during deployment or a crash).
- You change the instance count.
- Azure Databricks rebalances sessions across instances.
- An individual request is misrouted (rare).

## Limitations

The following limitations apply to horizontally scaled apps:

- Each workspace can have at most 20 horizontally scaled apps. Contact your Azure Databricks representative to raise this limit.
- Each horizontally scaled app can have at most 5 instances. Contact your Azure Databricks representative to raise this limit.
- The **Logs** tab shows logs from a single instance at a time. To view logs across all instances, enable [app telemetry](<observability/_index.md>).
