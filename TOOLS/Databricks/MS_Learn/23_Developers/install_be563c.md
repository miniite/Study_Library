---
id: "TOOLS/Databricks/MS_Learn/23_Developers/install_be563c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/install"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install Databricks Connect for Scala

**Learn page** · `install-set-up-deploy` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/install)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to install Databricks Connect for Scala. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/install](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/scala/install); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article describes how to install the Databricks Connect for Scala client. See [Databricks Connect for Scala](<scala_be49f3.md>).

## Requirements

Before installing Databricks Connect, make sure your workspace and local environment meet the requirements. See [Databricks Connect usage requirements](<requirements.md>).

## Install the Databricks Connect client

This section describes how to install the Databricks Connect client with `sbt`, Maven, or Gradle.

Note

If you already have the Databricks IDE extension installed, you can install Databricks Connect for Databricks Runtime 13.3 LTS and above using the extension. See [Debug code using Databricks Connect for the Databricks IDE extension](<databricks_connect.md>).

### Add a reference to the Databricks Connect client

To set up the Databricks Connect client, first add a reference to the client. In your Scala project's build file such as `build.sbt` for `sbt`, `pom.xml` for Maven, or `build.gradle` for Gradle, add the following reference to the Databricks Connect client. Replace the version number with the version of the Databricks Connect library that matches the Databricks Runtime version on your cluster. You can find the Databricks Connect library version numbers in the [Maven central repository (for Databricks Runtime 16.4 LTS and below)](https://central.sonatype.com/artifact/com.databricks/databricks-connect/versions) or the [Maven central repository (for Databricks Runtime 17.0 and above)](https://central.sonatype.com/artifact/com.databricks/databricks-connect_2.13/versions).

#### Sbt

```
libraryDependencies += "com.databricks" % "databricks-connect" % "14.0.0"
```

Or for Databricks Connect 17.0 and above:

```
libraryDependencies += "com.databricks" %% "databricks-connect" % "17.3.+"
```

#### Maven

```xml
<dependency>
  <groupId>com.databricks</groupId>
  <artifactId>databricks-connect</artifactId>
  <version>14.0.0</version>
</dependency>
```

Or for Databricks Connect 17.0 and above:

```xml
<dependency>
  <groupId>com.databricks</groupId>
  <artifactId>databricks-connect_2.13</artifactId>
  <version>17.3.2</version>
</dependency>
```

#### Gradle

```
implementation 'com.databricks.databricks-connect:14.0.0'
```

Or for Databricks Connect 17.0 and above:

```
implementation 'com.databricks.databricks-connect_2.13:17.3.2'
```

## Next steps

After you have installed Databricks Connect, you need to configure a connection to Databricks. See [Compute configuration for Databricks Connect](<cluster_config/_index.md>).
