---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/powerbi/02_Configure_credentials_with_a_REST"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Power BI task for jobs - Configure credentials with a REST API

[← Requirements + Configure a Power BI task](<01_Requirements_Configure_a_Power_BI.md>) · [overview ↑](<_index.md>) · section 2/2 of [Power BI task for jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Configure a Power BI task in a Lakeflow Job to orchestrate Power BI semantic model refreshes automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To set the semantic model's service principal credentials with a REST API instead of the Power BI UI, use either the Microsoft Fabric Connections API or the Power BI REST API:

- The [Microsoft Fabric Connections API](https://learn.microsoft.com/en-us/rest/api/fabric/core/connections) sets credentials on the connection and works for all connection types: cloud, on-premises data gateway, and VNet data gateway.
- The [Microsoft Power BI REST API](https://learn.microsoft.com/en-us/rest/api/power-bi/gateways) sets credentials on a data source. It works for on-premises data gateway connections and cloud data sources.

To authenticate with a Azure Databricks service principal, use the `Basic` credential type with the service principal application ID as the username and its secret as the password.

### Microsoft Fabric Connections API

Use the Microsoft Fabric Connections API to update the credentials on the connection that the semantic model uses. The Fabric API requires a Microsoft Entra ID access token, and the identity you use must have permission for the connection (or Power BI gateway admin permission for a gateway connection). For how to acquire a token, see the [Microsoft Fabric REST API documentation](https://learn.microsoft.com/en-us/rest/api/fabric/articles/get-started/fabric-api-quickstart).

The steps depend on whether Power BI connects through a cloud connection or an on-premises data gateway.

**Cloud connection**

1. List the connections that the identity can access and find the `ShareableCloud` connection for your Azure Databricks SQL warehouse. Note its `id`.

   ```http
   GET https://api.fabric.microsoft.com/v1/connections
   ```

   For details, see the Microsoft documentation on [List Connections](https://learn.microsoft.com/en-us/rest/api/fabric/core/connections/list-connections).
2. Update the connection's credentials, using the connection `id`. Pass the service principal credentials directly:

   ```http
   PATCH https://api.fabric.microsoft.com/v1/connections/{connectionId}
   ```

   ```json
   {
     "connectivityType": "ShareableCloud",
     "credentialDetails": {
       "credentials": {
         "credentialType": "Basic",
         "username": "<service-principal-application-id>",
         "password": "<service-principal-secret>"
       }
     }
   }
   ```

   For details, see the Microsoft documentation on [Update Connection](https://learn.microsoft.com/en-us/rest/api/fabric/core/connections/update-connection).

**On-premises data gateway**

1. List the connections that the identity can access and find the `OnPremisesGateway` connection for your Azure Databricks SQL warehouse. Note its `id` and `gatewayId`.

   ```http
   GET https://api.fabric.microsoft.com/v1/connections
   ```

   For details, see the Microsoft documentation on [List Connections](https://learn.microsoft.com/en-us/rest/api/fabric/core/connections/list-connections).
2. Get the gateway's public key, using the connection's `gatewayId`:

   ```http
   GET https://api.fabric.microsoft.com/v1/gateways/{gatewayId}
   ```

   For details, see the Microsoft documentation on [Get Gateway](https://learn.microsoft.com/en-us/rest/api/fabric/core/gateways/get-gateway).
3. Encrypt the service principal credentials with the gateway's public key. For details, see the Microsoft documentation on [Configure credentials programmatically](https://learn.microsoft.com/en-us/power-bi/developer/embedded/configure-credentials).
4. Update the connection, using the connection `id` from the first step. Send one `values` entry per gateway member:

   ```http
   PATCH https://api.fabric.microsoft.com/v1/connections/{connectionId}
   ```

   ```json
   {
     "connectivityType": "OnPremisesGateway",
     "credentialDetails": {
       "credentials": {
         "credentialType": "Basic",
         "values": [
           {
             "gatewayId": "<gateway-id>",
             "encryptedCredentials": "<encrypted credential data>"
           }
         ]
       }
     }
   }
   ```

   For details, see the Microsoft documentation on [Update Connection](https://learn.microsoft.com/en-us/rest/api/fabric/core/connections/update-connection).

Other connectivity types, such as a VNet data gateway (`VirtualNetworkGateway`), use the same endpoint with the credential payload for that type. For the full request schema, see the Microsoft documentation on [Update Connection](https://learn.microsoft.com/en-us/rest/api/fabric/core/connections/update-connection).

### Power BI REST API

You can also use the Power BI REST API to update the credentials for the data source. The Power BI REST API requires a Microsoft Entra ID access token. The steps are the same whether Power BI connects through a cloud data source or an on-premises data gateway, but the requirements differ:

- **Cloud data source (no gateway)**: You must be the semantic model owner. Send the credentials directly and set `encryptionAlgorithm` to `None`.
- **On-premises data gateway**: You must have gateway admin permission. Encrypt the credentials with the gateway's public key and set `encryptionAlgorithm` to `RSA-OAEP`.

1. Get the semantic model's data sources and find the Azure Databricks data source. Note its `datasourceId` and `gatewayId`. Power BI binds a cloud data source to an automatically provisioned cloud gateway, so a `gatewayId` is present even without an on-premises gateway.

   ```http
   GET https://api.powerbi.com/v1.0/myorg/datasets/{datasetId}/datasources
   ```

   For details, see the Microsoft documentation on [Get Datasources](https://learn.microsoft.com/en-us/rest/api/power-bi/datasets/get-datasources).
2. Update the credentials for that data source, setting `encryptionAlgorithm` for your connection type. The following example is for a cloud data source, with `encryptionAlgorithm` set to `None`:

   ```http
   PATCH https://api.powerbi.com/v1.0/myorg/gateways/{gatewayId}/datasources/{datasourceId}
   ```

   ```json
   {
     "credentialDetails": {
       "credentialType": "Basic",
       "credentials": "{\"credentialData\":[{\"name\":\"username\",\"value\":\"<service-principal-application-id>\"},{\"name\":\"password\",\"value\":\"<service-principal-secret>\"}]}",
       "encryptedConnection": "Encrypted",
       "encryptionAlgorithm": "None",
       "privacyLevel": "None"
     }
   }
   ```

   For an on-premises data gateway, encrypt the credentials with the gateway's public key, replace the `credentials` value with the encrypted data, and set `encryptionAlgorithm` to `RSA-OAEP`.

   For details, see the Microsoft documentation on [Update Datasource](https://learn.microsoft.com/en-us/rest/api/power-bi/gateways/update-datasource). For a PowerShell example that retrieves the gateway public key and encrypts the credentials, see the [Databricks M2M OAuth credentials management sample](https://github.com/databricks-solutions/power-bi-on-databricks-quickstarts/tree/main/13.%20M2M%20OAuth%20Credentials%20Management). For details on encrypting credentials, see the Microsoft documentation on [Configure credentials programmatically](https://learn.microsoft.com/en-us/power-bi/developer/embedded/configure-credentials).

## Troubleshooting

Don't edit a semantic model in the Power BI service while a Power BI task updates it. Doing so can leave the model stuck on **Pending changes**.

For information about troubleshooting publishing to Power BI, see [Troubleshoot publishing to Power BI](<../../24_Technology_partners/troubleshooting.md>). If you are still having trouble, you can submit product feedback. See [Submit product feedback](https://learn.microsoft.com/en-us/azure/databricks/resources/ideas).

## Additional resources

- [Power BI task](<../../23_Developers/job_task_types.md#power-bi-task>): Define a Power BI task as code with Declarative Automation Bundles.
- [Publish to the Power BI service from Azure Databricks](<../../24_Technology_partners/service/_index.md>): Set up Power BI with Unity Catalog.
- [Best practices for jobs governance](<../privileges_e21d18/04_Best_practices_for_jobs_governance.md#best-practices-for-jobs-governance>): Follow jobs governance best practices.
