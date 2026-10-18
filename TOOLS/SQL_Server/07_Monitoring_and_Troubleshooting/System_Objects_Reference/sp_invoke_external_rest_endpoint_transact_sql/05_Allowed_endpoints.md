---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/05_Allowed_endpoints"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Allowed endpoints

[← Response format](<04_Response_format.md>) · [Throttling →](<06_Throttling.md>) · section 5/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> This list only applies to Azure SQL Database and Azure SQL Managed Instance.

Only calls to endpoints for the following services are allowed:

| Azure Service | Domain |
| --- | --- |
| Azure Functions | `*.azurewebsites.net` |
| Azure Apps Service | `*.azurewebsites.net` |
| Azure App Service Environment | `*.appserviceenvironment.net` |
| Azure Static Web Apps | `*.azurestaticapps.net` |
| Azure Logic Apps | `*.logic.azure.com` |
| Azure Event Hubs | `*.servicebus.windows.net` |
| Azure Event Grid | `*.eventgrid.azure.net` |
| Azure AI Services | `*.cognitiveservices.azure.com`<br />`*.api.cognitive.microsoft.com` |
| Azure OpenAI | `*.openai.azure.com` |
| PowerApps / Dataverse | `*.api.crm.dynamics.com` |
| Microsoft Dynamics | `*.dynamics.com` |
| Azure Container Instances | `*.azurecontainer.io` |
| Azure Container Apps | `*.azurecontainerapps.io` |
| Power BI | `api.powerbi.com` |
| Microsoft Graph | `graph.microsoft.com` |
| Analysis Services | `*.asazure.windows.net` |
| IoT Central | `*.azureiotcentral.com` |
| API Management | `*.azure-api.net` |
| Azure Blob Storage | `*.blob.core.windows.net` |
| Azure Files | `*.file.core.windows.net` |
| Azure Queue Storage | `*.queue.core.windows.net` |
| Azure Table Storage | `*.table.core.windows.net` |
| Azure Communication Services | `*.communications.azure.com` |
| Bing Search | `api.bing.microsoft.com` |
| Azure Key Vault | `*.vault.azure.net` |
| Azure AI Search | `*.search.windows.net` |
| Azure Maps | `*.atlas.microsoft.com` |
| Azure AI Translator | `api.cognitive.microsofttranslator.com` |

[Outbound firewall rules for Azure SQL Database and Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/azure-sql/database/outbound-firewall-rule-overview) control mechanism can be used to further restrict outbound access to external endpoints.

> **Note**
> If you want to invoke a REST service that isn't within the allowed list, you can use API Management to securely expose the desired service and make it available to `sp_invoke_external_rest_endpoint`.

## Limits

#### Payload size

Payload, both when received and when sent, is UTF-8 encoded when sent over the wire. In that format, its size is limited to 100 MB.

#### URL length

The maximum URL length (generated after using the *@url* parameter and adding the specified credentials to the query string, if any) is 8 KB; the maximum query string length (query string + credential query string) is 4 KB.

#### Headers size

The maximum request and response header size (all header fields: headers passed via *@headers* parameter + credential header + system supplied headers) is 8 KB.
