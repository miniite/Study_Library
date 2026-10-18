---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_get_started"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-get-started"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Azure Functions

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Take the first steps toward working with Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-get-started](https://learn.microsoft.com/en-us/azure/azure-functions/functions-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you implement your system's logic as event-driven, readily available blocks of code. These code blocks are called functions. This article helps you find the most useful Azure Functions content quickly. For more general information about Azure Functions, see the [Introduction to Azure Functions](<functions_overview.md>).

Choose your preferred development language at the top of the article. 

## Create your first function

Complete a quickstart article to create and deploy your first functions in less than five minutes. 

You can create your first function by using one of the following tools:

+ [Azure Developer CLI (azd)](<../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>)

+ [Command line](<../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)

+ [Visual Studio Code](<../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
+ [Visual Studio](<../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>)
+ [Eclipse](<../02_Quickstarts_and_Samples/functions_create_maven_eclipse.md>)

+ [Gradle](<../02_Quickstarts_and_Samples/functions_create_first_java_gradle.md>)

+ [IntelliJ IDEA](<../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>) 

+ [Quarkus](<../02_Quickstarts_and_Samples/functions_create_first_quarkus/_index.md>)

+ [Spring Cloud](https://learn.microsoft.com/en-us/azure/developer/java/spring-framework/getting-started-with-spring-cloud-function-in-azure?toc=/azure/azure-functions/toc.json)
Besides the natively supported programming languages, you can use [custom handlers](<../04_Languages_and_Development/functions_custom_handlers/_index.md>) to create functions in any language that supports HTTP primitives. To use custom handlers to write your function code in Rust, see [Create a Rust function in Azure using Visual Studio Code](<../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>). 
Get started with Go on Azure Functions:

+ [Command line quickstart](<../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
## Review end-to-end samples

These sites let you browse existing functions reference projects and samples in your desired language:
## Review end-to-end samples

+ [Azure Functions Go worker samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples)
+ [Awesome azd template library](https://azure.github.io/awesome-azd/?tags=functions&tags=dotnetCsharp)
+ [Azure Functions samples in GitHub](https://github.com/search?q=topic%3Aazure-functions+org%3AAzure-Samples+fork%3Atrue+language%3AC%23&type=repositories&l=C%23)
+ [Azure samples browser](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&languages=csharp&products=azure-functions) 
+ [Awesome azd template library](https://azure.github.io/awesome-azd/?tags=functions&tags=java)
+ [Azure Functions samples in GitHub](https://github.com/search?q=topic%3Aazure-functions+org%3AAzure-Samples+fork%3Atrue+language%3AJava&type=repositories&l=Java)
+ [Azure samples browser](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&languages=java&products=azure-functions)
+ [Awesome azd template library](https://azure.github.io/awesome-azd/?tags=functions&tags=javascript)
+ [Azure Functions samples in GitHub](https://github.com/search?q=topic%3Aazure-functions+org%3AAzure-Samples+fork%3Atrue+language%3AJavaScript&type=repositories)
+ [Azure samples browser](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&languages=javascript&products=azure-functions)
+ [Awesome azd template library](https://azure.github.io/awesome-azd/?tags=functions&tags=typescript)
+ [Azure Functions samples in GitHub](https://github.com/search?q=topic%3Aazure-functions+org%3AAzure-Samples+fork%3Atrue+language%3ATypeScript+&type=repositories)
+ [Azure samples browser](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&languages=typescript&products=azure-functions)
+ [Awesome azd template library](https://azure.github.io/awesome-azd/?tags=functions&tags=powershell)
+ [Azure Functions samples in GitHub](https://github.com/search?q=topic%3Aazure-functions+org%3AAzure-Samples+fork%3Atrue+language%3APowerShell&type=repositories) 
+ [Azure samples browser](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&languages=powershell&products=azure-functions)
+ [Awesome azd template library](https://azure.github.io/awesome-azd/?tags=functions&tags=python)
+ [Azure Functions samples in GitHub](https://github.com/search?q=topic%3Aazure-functions+org%3AAzure-Samples+fork%3Atrue+language%3APython+&type=repositories) 
+ [Azure samples browser](https://learn.microsoft.com/en-us/samples/browse/?expanded=azure&languages=python&products=azure-functions)

## Scenarios

Here are some common scenarios to help you get started: 

+ [Process file uploads](<functions_scenarios/01_Process_file_uploads.md#process-file-uploads>)
+ [Real-time stream and event processing](<functions_scenarios/02_Real_time_stream_and_event_process.md#real-time-stream-and-event-processing>)
+ [Build AI-enabled apps](<functions_scenarios/03_Build_AI_enabled_apps.md#build-ai-enabled-apps>)
+ [Run scheduled tasks](<functions_scenarios/04_Run_scheduled_tasks.md#run-scheduled-tasks>)
+ [Build a scalable web API](<functions_scenarios/05_Build_a_scalable_web_API.md#build-a-scalable-web-api>)
+ [Build a serverless workflow](<functions_scenarios/06_Build_a_serverless_workflow.md#build-a-serverless-workflow>)
+ [Respond to database changes](<functions_scenarios/07_Respond_to_database_changes.md#respond-to-database-changes>)
+ [Create reliable message systems](<functions_scenarios/08_Create_reliable_message_systems.md#create-reliable-message-systems>)

## Explore an interactive tutorial

Complete one of the following interactive training modules to learn more about Functions:

+ [Well-Architected Framework - Performance efficiency](https://learn.microsoft.com/en-us/training/modules/azure-well-architected-performance-efficiency/)
+ [Azure Functions triggers and bindings](<../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>)

To learn even more, see the [full listing of interactive tutorials](https://learn.microsoft.com/en-us/training/browse/?expanded=azure&products=azure-functions).
 
## Related content

Learn more about developing functions by reviewing one of these C# reference articles:

+ [In-process C# class library functions](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>)
+ [Isolated worker process C# class library functions](<../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>)
Learn more about developing functions by reviewing the [Java language reference](<../04_Languages_and_Development/functions_reference_java/_index.md>) article. 
Learn more about developing functions by reviewing the [Node.js language reference](<../04_Languages_and_Development/functions_reference_node/_index.md>) article. 
Learn more about developing functions by reviewing the [PowerShell language reference](<../04_Languages_and_Development/functions_reference_powershell/_index.md>) article. 
Learn more about developing functions by reviewing the [Python language reference](<../04_Languages_and_Development/functions_reference_python/_index.md>) article. 
Learn more about developing functions using Rust and other languages by reviewing the [custom handlers](<../04_Languages_and_Development/functions_custom_handlers/_index.md>) documentation. 
Learn more about developing functions by reviewing the [Go developer reference](<../04_Languages_and_Development/functions_reference_go/_index.md>) guide. 

You might also be interested in these articles:

+ [Deployment technologies in Azure Functions](<../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>)
+ [Monitor executions in Azure Functions](<../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>) 
+ [Best practices for reliable Azure Functions](<../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/_index.md>)
+ [Securing Azure Functions](<../07_Security_Monitoring_and_Troubleshooting/security_concepts/_index.md>)
+ [What is Durable Task?](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task)
