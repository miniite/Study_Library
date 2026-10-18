---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deploy_container_apps/02_Create_and_test_the_local_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first containerized functions on Azure Container Apps - Create and test the local functions project

[← Choose your development language + Prerequisites](<01_Choose_your_development_language_P.md>) · [Build the container image and verify locally →](<03_Build_the_container_image_and_veri.md>) · section 2/8 of [Create your first containerized functions on Azure Container Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Get started with Azure Functions on Azure Container Apps by deploying your first function app from a Linux image in a container registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a terminal or command prompt, run the following command for your chosen language to create a function app project in the current folder:  

```console
func init --worker-runtime dotnet-isolated --docker
```
In an empty folder, run the following command to generate the Functions project from a [Maven archetype](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html):

**Bash**
```bash
mvn archetype:generate -DarchetypeGroupId=com.microsoft.azure -DarchetypeArtifactId=azure-functions-archetype -DjavaVersion=8 -Ddocker
```
**PowerShell**
```powershell
mvn archetype:generate "-DarchetypeGroupId=com.microsoft.azure" "-DarchetypeArtifactId=azure-functions-archetype" "-DjavaVersion=8" "-Ddocker"
```
**Cmd**
```cmd
mvn archetype:generate "-DarchetypeGroupId=com.microsoft.azure" "-DarchetypeArtifactId=azure-functions-archetype" "-DjavaVersion=8" "-Ddocker"
```
---

The `-DjavaVersion` parameter tells the Functions runtime which version of Java to use. Use `-DjavaVersion=11` if you want your functions to run on Java 11. When you don't specify `-DjavaVersion`, Maven defaults to Java 8. For more information, see [Java versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-java#java-versions).

> **Important**
> The `JAVA_HOME` environment variable must be set to the install location of the correct version of the JDK to complete this article.

Maven asks you for values needed to finish generating the project on deployment.
Follow the prompts and provide the following information:

| Prompt | Value | Description |
| ------ | ----- | ----------- |
| **groupId** | `com.fabrikam` | A value that uniquely identifies your project across all projects, following the [package naming rules](https://docs.oracle.com/javase/specs/jls/se6/html/packages.html#7.7) for Java. |
| **artifactId** | `fabrikam-functions` | A value that is the name of the jar, without a version number. |
| **version** | `1.0-SNAPSHOT` | Select the default value. |
| **package** | `com.fabrikam.functions` | A value that is the Java package for the generated function code. Use the default. |

Type `Y` or press Enter to confirm.

Maven creates the project files in a new folder named _artifactId_, which in this example is `fabrikam-functions`.

The `--docker` option generates a *Dockerfile* for the project, which defines a suitable container for use with Azure Functions and the selected runtime.

Navigate into the project folder:

```console
cd fabrikam-functions
```
Use the following command to add a function to your project, where the `--name` argument is the unique name of your function and the `--template` argument specifies the function's trigger. `func new` creates a C# code file in your project.

```console
func new --name HttpExample --template "HTTP trigger"
```

Use the following command to add a function to your project, where the `--name` argument is the unique name of your function and the `--template` argument specifies the function's trigger. `func new` creates a subfolder matching the function name that contains a configuration file named *function.json*.

```console
func new --name HttpExample --template "HTTP trigger"
```
To test the function locally, start the local Azure Functions runtime host in the root of the project folder.
To ensure the function can be called later when hosted in Docker, check that the authorization level is set to `AuthorizationLevel.Anonymous`, or set it if not already configured.
After you see the `HttpExample` endpoint written to the output, navigate to that endpoint. You should see a welcome message in the response output.
After you see the `HttpExample` endpoint written to the output, navigate to `http://localhost:7071/api/HttpExample?name=Functions`. The browser must display a "hello" message that echoes back `Functions`, the value supplied to the `name` query parameter.

Press **Ctrl**+**C** (**Command**+**C** on macOS) to stop the host.
