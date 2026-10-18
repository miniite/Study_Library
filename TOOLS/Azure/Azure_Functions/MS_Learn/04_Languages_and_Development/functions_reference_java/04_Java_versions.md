---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_java/04_Java_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Java developer guide - Java versions

[← Triggers and annotations](<03_Triggers_and_annotations.md>) · [JDK runtime availability and support →](<05_JDK_runtime_availability_and_suppo.md>) · section 4/14 of [Azure Functions Java developer guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/14)** - Understand how to develop functions with Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-java); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The version of Java on which your app runs in Azure is specified in the `pom.xml` file. Unless you specify a Java version when you generate the project, the Maven archetype generates a `pom.xml` file for Java 17. The Java version in `pom.xml` should match the version of Java on which you develop and test your app locally.

### Supported versions

The following table shows current supported Java versions for each major version of the Functions runtime, by operating system:

| Functions version | Java versions (Windows) | Java versions (Linux) |
| ----- | ----- | --- |
| 4.x | 21 <br/>17 <br/>11 <br/>8 | 21 <br/>17 <br/>11 <br/>8 |
| 3.x | 11 <br/>8 | 11 <br/>8 |
| 2.x | 8 | n/a |

> **Important**
> If an existing Java 8, 11, or 17 app on a Linux Elastic Premium or Dedicated (App Service) plan uses a Debian Bullseye managed image, [update the app to an Ubuntu Noble image](<../../06_Hosting_Scale_and_Networking/set_runtime_version/05_Update_the_managed_Linux_image.md#update-the-managed-linux-image>) to remain on a supported Linux distribution.

### Specify the deployment version

You can control the version of Java targeted by the Maven archetype by using the `-DjavaVersion` parameter. This parameter must match [supported Java versions](<../supported_languages/01_Languages_by_runtime_version.md#languages-by-runtime-version>). 

The Maven archetype generates a pom.xml that targets the specified Java version. The following elements in pom.xml indicate the Java version to use:

| Element |  Java 8 value | Java 11 value | Java 17 value | Java 21 value | Description |
| ---- | ---- | ---- | ---- | ---- | --- |
| **`Java.version`** | 1.8 | 11 | 17 | 21 | Version of Java used by the maven-compiler-plugin. |
| **`JavaVersion`** | 8 | 11 | 17 | 21 | Java version hosted by the function app in Azure. |

The following examples show the settings for Java 8 in the relevant sections of the pom.xml file:

#### `Java.version`

#### `JavaVersion`

> **Important**
> You must have the JAVA_HOME environment variable set correctly to the JDK directory that is used during code compiling using Maven. Make sure that the version of the JDK is at least as high as the `Java.version` setting. 

### Specify the deployment OS

Maven also lets you specify the operating system on which your function app runs in Azure. Use the `os` element to choose the operating system. 

| Element |  Windows | Linux | Docker |
| ---- | ---- | ---- | --- |
| **`os`** | `windows` | `linux` | `docker` |

The following example shows the operating system setting in the `runtime` section of the pom.xml file:
