---
id: "TOOLS/Databricks/MS_Learn/19_Apps/networking/03_Deploy_apps_in_Private_Link_enviro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure networking for Databricks Apps - Deploy apps in Private Link environments

[← Egress controls](<02_Egress_controls.md>) · [Encryption and traffic routing →](<04_Encryption_and_traffic_routing.md>) · section 3/4 of [Configure networking for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This article explains how to configure networking for your re:\[app].
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/networking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your workspace uses front-end private connectivity, you must complete additional configuration steps to deploy and use Databricks apps. Without this configuration, app deployments might fail or users might be unable to reach the app.

### DNS configuration

You must configure conditional DNS forwarding for the `databricksapps.com` domain so that app URLs resolve to private IP addresses instead of public IP addresses. Without this configuration, users behind a private network can't reach deployed apps.

Add conditional forwarding rules for the following domains to your Azure DNS server:

- `*.databricksapps.com`
- `*.azuredatabricks.net`
- `*.privatelink.azuredatabricks.net`

Verify that your VNet links to the Azure Private DNS Zone. For detailed DNS setup instructions, see  [Custom DNS configuration](<../../26_Security_compliance/front_end_private_connect/_index.md>).

### Egress requirements

In Private Link environments with restricted egress, apps require outbound connectivity to specific domains during both build time and runtime. See [Required egress domains for app deployment](#required-egress-domains) for the full list of domains to allowlist.

To configure egress for apps in a Private Link environment:

1. Create or update a [network connectivity configuration (NCC)](<../../26_Security_compliance/serverless_network_security.md#ncc>) and attach it to the workspace hosting your app.
2. Create or update a [network policy](<../../26_Security_compliance/manage_network_policies/_index.md>) to allowlist the [required domains](#required-egress-domains).
3. Use dry-run mode first to validate your configuration without blocking traffic.
4. Review the `system.access.outbound_network` system table for any denied connection attempts during app deployment.

### Troubleshoot Private Link deployment failures

If your app fails to deploy in a Private Link environment:

1. **Check egress denial logs.** Query the `system.access.outbound_network` system table for recent denial events. See [Check denial logs](<../../26_Security_compliance/manage_network_policies/_index.md>).

   ```sql
   SELECT *
   FROM system.access.outbound_network
   WHERE event_time >= CURRENT_TIMESTAMP() - INTERVAL 2 HOUR
   ORDER BY event_time DESC;
   ```
2. **Verify DNS resolution.** Confirm that your app's URL resolves to a private IP address, not a public IP address. Use `nslookup` from within your private network to check:

   ```bash
   nslookup <your-app-name>.databricksapps.com
   ```

   For AWS GovCloud, use `<your-app-name>.aws-gov.databricksapps.us`. For AWS GovCloud DoD, use `<your-app-name>.aws-dod.databricksapps.mil`.
3. **Review network policy configuration.** Verify the [required domains](#required-egress-domains) are in the allowlist. Missing domains for package repositories (`pypi.org`, `registry.npmjs.org`) are the most common cause of build failures.
4. **Restart the app.** After updating network policies, redeploy or restart the app so the updated policies take effect. See [Restart or redeploy serverless workloads](<../../26_Security_compliance/manage_network_policies/_index.md>).
