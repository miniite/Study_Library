---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_quarkus/01_Prerequisites_Create_the_app_proje"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy serverless Java apps with Quarkus on Azure Functions - Prerequisites + Create the app project

[← overview](<_index.md>) · [Test the function locally →](<02_Test_the_function_locally.md>) · section 1/5 of [Deploy serverless Java apps with Quarkus on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to develop, build, and deploy a serverless Java app by using Quarkus on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

* The [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/overview) installed on your own computer. 
* An [Azure account](https://azure.microsoft.com/). 
* [Java JDK 17](https://learn.microsoft.com/en-us/azure/developer/java/fundamentals/java-support-on-azure) with `JAVA_HOME` configured appropriately. This article was written with Java 17 in mind, but Azure Functions and Quarkus also support older versions of Java.
* [Apache Maven 3.8.1+](https://maven.apache.org).

Use the following command to clone the sample Java project for this article. The sample is on [GitHub](https://github.com/Azure-Samples/quarkus-azure).

```bash
git clone https://github.com/Azure-Samples/quarkus-azure
cd quarkus-azure
git checkout 2023-01-10
cd functions-quarkus
```

If you see a message about being in **detached HEAD** state, this message is safe to ignore. Because this article does not require any commits, detached HEAD state is appropriate.

Explore the sample function. Open the *functions-quarkus/src/main/java/io/quarkus/GreetingFunction.java* file. 

Run the following command. The `@Funq` annotation makes your method (in this case, `funqyHello`) a serverless function. 

```java
@Funq
public String funqyHello() {
    return "hello funqy";
}
```

Azure Functions Java has its own set of Azure-specific annotations, but these annotations aren't necessary when you're using Quarkus on Azure Functions in a simple capacity as we're doing here. For more information about Azure Functions Java annotations, see the [Azure Functions Java developer guide](<../../04_Languages_and_Development/functions_reference_java/_index.md>).

Unless you specify otherwise, the function's name is the same as the method name. You can also use the following command to define the function name with a parameter to the annotation:

```java
@Funq("alternateName")
public String funqyHello() {
    return "hello funqy";
}
```

The name is important. It becomes a part of the REST URI to invoke the function, as shown later in the article.
