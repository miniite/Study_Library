---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_java/01_Java_function_basics_Create_Java_f"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Java developer guide - Java function basics + Create Java functions

[← overview](<_index.md>) · [Folder structure →](<02_Folder_structure.md>) · section 1/14 of [Azure Functions Java developer guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/14)** - Understand how to develop functions with Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Java function basics

A Java function is a `public` method, decorated with the annotation `@FunctionName`. This method defines the entry for a Java function, and must be unique in a particular package. The package can have multiple classes with multiple public methods annotated with `@FunctionName`. A single package is deployed to a function app in Azure. In Azure, the function app provides the deployment, execution, and management context for your individual Java functions.

## Programming model

The concepts of [triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) are fundamental to Azure Functions. Triggers start the execution of your code. Bindings give you a way to pass data to and return data from a function, without having to write custom data access code.

To make it easier to create Java functions, there are Maven-based tooling and archetypes that use predefined Java templates to help you create projects with a specific function trigger.    

### Maven-based tooling

The following developer environments have Azure Functions tooling that lets you create Java function projects: 

+ [Visual Studio Code](https://code.visualstudio.com/docs/java/java-azurefunctions)
+ [Eclipse](<../../02_Quickstarts_and_Samples/functions_create_maven_eclipse.md>)
+ [IntelliJ](<../../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>)

These articles show you how to create your first functions using your IDE of choice. 

### Project scaffolding

If you prefer command line development from the Terminal, the simplest way to scaffold Java-based function projects is to use `Apache Maven` archetypes. The Java Maven archetype for Azure Functions is published under the following _groupId_:_artifactId_: [com.microsoft.azure:azure-functions-archetype](https://central.sonatype.com/artifact/com.microsoft.azure/azure-functions-archetype). 

The following command generates a new Java function project using this archetype:

**Bash**

```bash
mvn archetype:generate \
    -DarchetypeGroupId=com.microsoft.azure \
    -DarchetypeArtifactId=azure-functions-archetype
```

**Cmd**

```cmd
mvn archetype:generate ^
    -DarchetypeGroupId=com.microsoft.azure ^
    -DarchetypeArtifactId=azure-functions-archetype
```

---

To get started using this archetype, see the [Java quickstart](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).
