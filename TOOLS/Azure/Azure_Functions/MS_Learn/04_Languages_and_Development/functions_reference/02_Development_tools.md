---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference/02_Development_tools"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer guide - Development tools

[← Code project](<01_Code_project.md>) · [Deployment →](<03_Deployment.md>) · section 2/5 of [Azure Functions developer guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn the Azure Functions concepts and techniques that you need to develop functions in Azure, across all programming languages and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following tools provide a local and integrated development and publishing experience for Azure Functions in your preferred language:

+ [Visual Studio](<../functions_develop_vs/_index.md>)
+ [Visual Studio Code](<../functions_develop_vs_code/_index.md>)

+ [Azure Functions Core Tools](<../functions_develop_local/_index.md>) (command prompt) 
+ [Eclipse](functions-create-maven-eclipse.md )

+ [Gradle](<../../02_Quickstarts_and_Samples/functions_create_first_java_gradle.md>)

+ [IntelliJ IDEA](<../../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>) 

+ [Quarkus](<../../02_Quickstarts_and_Samples/functions_create_first_quarkus/_index.md>)

+ [Spring Cloud](https://learn.microsoft.com/en-us/azure/developer/java/spring-framework/getting-started-with-spring-cloud-function-in-azure?toc=/azure/azure-functions/toc.json)

These tools integrate with [Azure Functions Core Tools](<../functions_develop_local/_index.md>) so that you can run and debug on your local computer using the Functions runtime. For more information, see [Code and test Azure Functions locally](<../functions_develop_local/_index.md>).

<a id="fileupdate"></a> There's also an editor in the Azure portal that you can use to update your code and your *function.json* definition file directly in the portal. Use this editor only for small changes or creating proof-of-concept functions. Always develop your functions locally, when possible. For more information, see [Create your first function in the Azure portal](<../functions_create_function_app_portal/_index.md>).
Portal editing is only supported for [Node.js version 3](<../functions_reference_node/_index.md>), which uses the function.json file.
