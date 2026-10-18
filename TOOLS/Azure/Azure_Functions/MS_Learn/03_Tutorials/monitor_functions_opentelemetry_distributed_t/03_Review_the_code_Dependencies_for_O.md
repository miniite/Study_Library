---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/monitor_functions_opentelemetry_distributed_t/03_Review_the_code_Dependencies_for_O"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing - Review the code - Dependencies for OpenTelemetry

[← Review the code - OpenTelemetry configuration](<02_Review_the_code_OpenTelemetry_conf.md>) · [Review the code - Function implementation →](<04_Review_the_code_Function_implement.md>) · section 3/7 of [Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to implement OpenTelemetry distributed tracing across multiple function calls in your function app. See how to monitor function calls, track performance, and gain observability into your serverless applications using Application Insights integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `src/otel-sample/requirements.txt` file includes the necessary packages for OpenTelemetry integration:

```text
azure-functions
azure-monitor-opentelemetry
requests
```

The `azure-monitor-opentelemetry` package provides the OpenTelemetry integration with Application Insights.  
The `src/otel-sample/package.json` file includes the necessary packages for OpenTelemetry integration:

```json
{
  "dependencies": {
    "@azure/functions": "^4.0.0",
    "@azure/functions-opentelemetry-instrumentation": "^0.1.0",
    "@azure/monitor-opentelemetry-exporter": "^1.0.0",
    "axios": "^1.6.0"
  }
}
```

The `@azure/functions-opentelemetry-instrumentation` and `@azure/monitor-opentelemetry-exporter` packages provide the OpenTelemetry integration with Application Insights.  
The `src/otel-sample/package.json` file includes the necessary packages for OpenTelemetry integration:

```json
{
  "dependencies": {
    "@azure/functions": "4.7.0",
    "@azure/functions-opentelemetry-instrumentation": "^0.2.0",
    "@azure/monitor-opentelemetry-exporter": "^1.0.0-beta.32",
    "@opentelemetry/api": "^1.9.0",
    "@opentelemetry/auto-instrumentations-node": "^0.67.0",
    "axios": "^1.12.0"
  }
}
```

The `@azure/functions-opentelemetry-instrumentation` and `@azure/monitor-opentelemetry-exporter` packages provide the OpenTelemetry integration with Application Insights. The `@opentelemetry/auto-instrumentations-node` package provides automatic instrumentation for Node.js libraries.  
The `.csproj` file includes the necessary packages for OpenTelemetry integration:

```xml
<PackageReference Include="Azure.Monitor.OpenTelemetry.Exporter" Version="1.4.0" />
<PackageReference Include="Microsoft.Azure.Functions.Worker.OpenTelemetry" Version="1.4.0" />
<PackageReference Include="OpenTelemetry.Instrumentation.Http" Version="1.10.0" />
```

These packages provide the OpenTelemetry integration with Application Insights and HTTP instrumentation for distributed tracing.  
The `pom.xml` file includes the necessary dependencies for OpenTelemetry integration:

```xml
<dependency>
    <groupId>com.microsoft.azure.functions</groupId>
    <artifactId>azure-functions-java-library</artifactId>
    <version>3.1.0</version>
</dependency>
<dependency>
    <groupId>com.microsoft.azure.functions</groupId>
    <artifactId>azure-functions-java-opentelemetry</artifactId>
    <version>1.1.0</version>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-api</artifactId>
    <version>1.49.0</version>
</dependency>
```

The `azure-functions-java-opentelemetry` package provides the OpenTelemetry integration, while the `opentelemetry-api` package provides the core OpenTelemetry API for distributed tracing.

The project also uses the Maven dependency plugin to download the OpenTelemetry Java agent during the build process:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-dependency-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <id>copy-otel-agent</id>
            <phase>package</phase>
            <goals>
                <goal>copy</goal>
            </goals>
            <configuration>
                <artifactItems>
                    <artifactItem>
                        <groupId>io.opentelemetry.javaagent</groupId>
                        <artifactId>opentelemetry-javaagent</artifactId>
                        <version>2.11.0</version>
                        <type>jar</type>
                        <outputDirectory>${project.build.directory}/azure-functions/${functionAppName}</outputDirectory>
                        <destFileName>opentelemetry-javaagent.jar</destFileName>
                    </artifactItem>
                </artifactItems>
            </configuration>
        </execution>
    </executions>
</plugin>
```

This agent is automatically attached to the Java runtime for distributed tracing instrumentation.
