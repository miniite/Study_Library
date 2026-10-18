---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_java"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Java developer guide

**Learn page, split into 14 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to develop functions with Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This guide contains detailed information to help you succeed developing Azure Functions using Java.

As a Java developer, if you're new to Azure Functions, consider first reading one of the following articles:

| Getting started | Concepts| Scenarios/samples |
| -- | -- | -- |
| <ul><li>[Java function using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)</li><li>[Java/Maven function with terminal/command prompt](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)</li><li>[Java function using Gradle](<../../02_Quickstarts_and_Samples/functions_create_first_java_gradle.md>)</li><li>[Java function using Eclipse](<../../02_Quickstarts_and_Samples/functions_create_maven_eclipse.md>)</li><li>[Java function using IntelliJ IDEA](<../../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>)</li></ul> | <ul><li>[Developer guide](<../functions_reference/_index.md>)</li><li>[Hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>)</li><li>[Performance&nbsp; considerations](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/_index.md>)</li></ul> | <ul><li>[Java samples with different triggers](https://learn.microsoft.com/en-us/samples/azure-samples/azure-functions-samples-java/azure-functions-java/)</li><li>[Event Hubs trigger and Azure Cosmos DB output binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db)</li><li>[Dependency injection samples](https://github.com/Azure/azure-functions-java-worker/tree/dev/samples/dependency-injection-example)</li></ul> |

## Sections (read in order)

1. [Java function basics + Create Java functions](<01_Java_function_basics_Create_Java_f.md>)
2. [Folder structure](<02_Folder_structure.md>)
3. [Triggers and annotations](<03_Triggers_and_annotations.md>)
4. [Java versions](<04_Java_versions.md>)
5. [JDK runtime availability and support](<05_JDK_runtime_availability_and_suppo.md>)
6. [Customize JVM](<06_Customize_JVM.md>)
7. [Third-party libraries](<07_Third_party_libraries.md>)
8. [Data type support](<08_Data_type_support.md>)
9. [Bindings](<09_Bindings.md>)
10. [Metadata](<10_Metadata.md>)
11. [Execution context](<11_Execution_context.md>)
12. [View logs and trace](<12_View_logs_and_trace.md>)
13. [Use dependency injection in Java Functions](<13_Use_dependency_injection_in_Java_F.md>)
14. [Next steps](<14_Next_steps.md>)
