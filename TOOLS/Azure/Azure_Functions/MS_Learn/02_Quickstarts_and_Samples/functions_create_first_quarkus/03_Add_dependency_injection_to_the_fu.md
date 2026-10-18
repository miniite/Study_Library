---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_quarkus/03_Add_dependency_injection_to_the_fu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy serverless Java apps with Quarkus on Azure Functions - Add dependency injection to the function

[← Test the function locally](<02_Test_the_function_locally.md>) · [Deploy the app to Azure →](<04_Deploy_the_app_to_Azure.md>) · section 3/5 of [Deploy serverless Java apps with Quarkus on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to develop, build, and deploy a serverless Java app by using Quarkus on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The open-standard technology Jakarta EE Contexts and Dependency Injection (CDI) provides dependency injection in Quarkus.

1. Add a new function that uses dependency injection.

    Create a *GreetingService.java* file in the *functions-quarkus/src/main/java/io/quarkus* directory. Use the following code as the source code of the file:

    ```java
    package io.quarkus;

    import javax.enterprise.context.ApplicationScoped;

    @ApplicationScoped
    public class GreetingService {

        public String greeting(String name) {
            return "Welcome to build Serverless Java with Quarkus on Azure Functions, " + name;
        }
        
    }
    ```

    Save the file.

    `GreetingService` is an injectable bean that implements a `greeting()` method. The method returns a `Welcome...` string message with a `name` parameter.

1. Open the existing *functions-quarkus/src/main/java/io/quarkus/GreetingFunction.java* file. Replace the class with the following code to add a new `gService` field and the `greeting` method:

    ```java
    package io.quarkus;

    import javax.inject.Inject;
    import io.quarkus.funqy.Funq;

    public class GreetingFunction {

        @Inject
        GreetingService gService;

        @Funq
        public String greeting(String name) {
            return gService.greeting(name);
        }

        @Funq
        public String funqyHello() {
            return "hello funqy";
        }

    }
    ```

    Save the file.

1. Access the new `greeting` function by using the `curl` command on your local terminal:

    ```bash
    curl -d '"Dan"' -X POST localhost:8080/api/greeting
    ```

    The output should look like this:

    ```output
    "Welcome to build Serverless Java with Quarkus on Azure Functions, Dan"
    ```

    > **Important**
    > Live Coding (also called dev mode) allows you to run the app and make changes on the fly. Quarkus will automatically recompile and reload the app when changes are made. This is a powerful and efficient style of developing that you'll use throughout this article.

    Before you move forward to the next step, stop Quarkus dev mode by selecting Ctrl+C.
