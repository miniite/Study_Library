---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/security_concepts"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Securing Azure Functions

**Learn page, split into 20 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to secure your Azure Functions code against common attacks by using best practices and built-in security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/index.yml) provides the hosting infrastructure for your function apps. This article provides security strategies for running your function code, and how App Service can help you secure your functions.

Azure App Service actively secures and hardens its platform components, including Azure virtual machines (VMs), storage, network connections, web frameworks, and management and integration features. App Service undergoes continuous, rigorous compliance checks to ensure that:

- [Each app is segregated from other Azure apps and resources](https://github.com/projectkudu/kudu/wiki/Azure-Web-App-sandbox).
- [Regular updates of VMs and runtime software](https://learn.microsoft.com/en-us/azure/app-service/overview-patch-os-runtime) address newly discovered vulnerabilities.
- Communication of secrets and connection strings between apps and other Azure resources like [Azure SQL Database](https://azure.microsoft.com/services/sql-database/) occurs only within Azure, without crossing any network boundaries. Stored secrets are always encrypted.
- All communications over App Service connectivity features like [Hybrid Connection](https://learn.microsoft.com/en-us/azure/app-service/app-service-hybrid-connections) are encrypted.
- All connections via remote management tools like Azure PowerShell, Azure CLI, Azure SDKs, and REST APIs are encrypted.
- Continuous threat management protects the infrastructure and platform against malware, distributed denial-of-service (DDoS) and man-in-the-middle attacks, and other threats.

For more information on infrastructure and platform security in Azure, see the [Azure Trust Center](https://www.microsoft.com/trust-center).

For a set of security recommendations that follow the [Microsoft cloud security benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/introduction), see [Azure Security Baseline for Azure Functions](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/functions-security-baseline).

While planning for secure development, deployment, and operation of serverless functions is much the same as for any web-based or cloud-hosted application, serverless applications are likely vulnerable to variations of traditional attacks. To learn more about potential attacks on serverless infrastructure, see the [OWASP Top 10: Serverless Interpretation](https://owasp.org/www-project-serverless-top-10/).

## Sections (read in order)

1. [Secure operation - Defender for Cloud](<01_Secure_operation_Defender_for_Clou.md>)
2. [Secure operation - Log and monitor](<02_Secure_operation_Log_and_monitor.md>)
3. [Secure operation - Secure HTTP endpoints](<03_Secure_operation_Secure_HTTP_endpo.md>)
4. [Secure operation - Require HTTPS](<04_Secure_operation_Require_HTTPS.md>)
5. [Secure operation - Function access keys](<05_Secure_operation_Function_access_k.md>)
6. [Secure operation - Disable administrative endpoints](<06_Secure_operation_Disable_administr.md>)
7. [Secure operation - Enable App Service Authentication/Authorization](<07_Secure_operation_Enable_App_Servic.md>)
8. [Secure operation - Use Azure API Management (APIM) to authenticate requests](<08_Secure_operation_Use_Azure_API_Man.md>)
9. [Secure operation - Permissions](<09_Secure_operation_Permissions.md>)
10. [Secure operation - Managing secrets](<10_Secure_operation_Managing_secrets.md>)
11. [Secure operation - Identity-based connections](<11_Secure_operation_Identity_based_co.md>)
12. [Secure operation - Set usage quotas](<12_Secure_operation_Set_usage_quotas.md>)
13. [Secure operation - Data validation](<13_Secure_operation_Data_validation.md>)
14. [Secure operation - Handle errors](<14_Secure_operation_Handle_errors.md>)
15. [Secure operation - Disable remote debugging](<15_Secure_operation_Disable_remote_de.md>)
16. [Secure operation - Restrict CORS access](<16_Secure_operation_Restrict_CORS_acc.md>)
17. [Secure operation - Store data encrypted](<17_Secure_operation_Store_data_encryp.md>)
18. [Secure operation - Secure related resources](<18_Secure_operation_Secure_related_re.md>)
19. [Secure deployment](<19_Secure_deployment.md>)
20. [Network security](<20_Network_security.md>)
