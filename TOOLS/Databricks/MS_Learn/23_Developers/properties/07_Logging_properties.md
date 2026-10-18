---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/07_Logging_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - Logging properties

[← SQL configuration properties](<06_SQL_configuration_properties.md>) · [Other feature properties →](<08_Other_feature_properties.md>) · section 7/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following logging properties are supported by the [Databricks JDBC Driver](<../jdbc_oss.md>). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `LogFileCount` | `10` | The maximum number of allowed log files |
| `LogFileSize` | `10` | The maximum allowed log file size, specified in MB |
| `LogLevel` | `OFF` | The logging level, which is a value 0 through 6:   - 0: Disable all logging. - 1: Enable logging on the FATAL level, which logs very severe error events that will lead the connector to abort. - 2: Enable logging on the ERROR level, which logs error events that might still allow the connector to continue running. - 3: Enable logging on the WARNING level, which logs events that might result in an error if action is not taken. - 4: Enable logging on the INFO level, which logs general information that describes the progress of the connector. - 5: Enable logging on the DEBUG level, which logs detailed information that is useful for debugging the connector. - 6: Enable logging on the TRACE level, which logs all connector activity.   Use this property to enable or disable logging in the connector and to specify the amount of detail included in log files. |
| `LogPath` | To determine the default path for logs, the driver uses the value set for these system properties, in this priority order:   - `user.dir` - `java.io.tmpdir` - the current directory, in other words `.` | The full path to the folder where the connector saves log files when logging is enabled, as a string. To ensure that the connection URL is compatible with all JDBC applications, escape the backslashes (`\`) in your file path by typing another backslash. If the `LogPath` value is invalid, the connector sends the logged information to the standard output stream (System.out). |

### Enable and configure logging

The JDBC driver supports the [Simple Logging Facade for Java (SLF4J)](https://www.slf4j.org/) and [java.util.logging (JUL)](https://docs.oracle.com/javase/8/docs/api/java/util/logging/package-summary.html) frameworks. The driver uses the JUL logging framework by default.

To enable and configure logging for the JDBC driver:

1. Enable the logging framework that you want to use:

   - For SLF4J logging, set the system property `-Dcom.databricks.jdbc.loggerImpl=SLF4JLOGGER` and provide the SLF4J binding implementation (compatible with SLF4J version 2.0.13 and above) and corresponding configuration file in the classpath.
   - For JUL logging, set the system property `-Dcom.databricks.jdbc.loggerImpl=JDKLOGGER`. This is the default.
2. Set the `LogLevel` property on the connection string to the desired level of information to include in log files.
3. Set the `LogPath` property on the connection string to the full path to the folder where you want to save log files.

   For example, the following connection URL enables logging level 6 and saves the log files to the C:temp folder:

   ```
   jdbc: databricks://localhost:11000;LogLevel=6;LogPath=C:\\temp
   ```
4. Restart your JDBC application and reconnect to the server to apply the settings.
