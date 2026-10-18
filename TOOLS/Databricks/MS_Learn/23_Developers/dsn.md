---
id: "TOOLS/Databricks/MS_Learn/23_Developers/dsn"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an ODBC DSN for the Databricks ODBC Driver

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create an ODBC Data Source Name (DSN) for the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/dsn); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to create an ODBC Data Source Name (DSN) for the [Databricks ODBC Driver](<odbc.md>).

Create your DSN as follows, depending on your operating system.

- [Create an ODBC DSN with Windows](#windows)
- [Create an ODBC DSN with macOS](#macos)
- [Create an ODBC DSN with Linux](#linux)

## Create an ODBC DSN with Windows

1. From the Start menu, search for **ODBC Data Sources** to launch the **ODBC Data Source Administrator**.
2. Click the **Drivers** tab to verify that the ODBC Driver is installed.
3. Click the **User DSN** or **System DSN** tab and then click **Add**.
4. Select **Databricks ODBC Driver** from the list of installed drivers and then click **Finish**.
5. In the **Databricks ODBC Driver DSN Setup** dialog, configure the following settings:

   | Field | Value |
   | --- | --- |
   | **Data Source Name** | A name for the DSN. |
   | **Host(s)** | The **Server Hostname** value from your Azure Databricks compute resource. |
   | **Port** | `443` |
   | **Mechanism** | An authentication mechanism. See [Authentication settings for the Databricks ODBC Driver](<authentication_fdbf89/_index.md>). |

   Configure the following additional settings:

   - Click **HTTP Options**. In the dialog, enter the **HTTP Path** value from your Azure Databricks compute resource and then click **OK**.
   - Click **SSL Options**. In the dialog, select the **Enable SSL** check box and then click **OK**.

   To get the **Server Hostname** and **HTTP Path** values, see [Compute settings for the Databricks ODBC Driver](<compute.md>).
6. Click **Test** to verify the connection. Review the results and then click **OK**.
7. Click **OK** to finish creating the DSN.

To use your DSN with your target app, tool, client, SDK, or API, see [Technology partners](<../24_Technology_partners/integrations.md>) or your provider's documentation.

## Create an ODBC DSN with macOS

1. Install [ODBC Manager](http://www.odbcmanager.net) for macOS in one of the following ways:

   - [Install ODBC Manager by using Homebrew](https://formulae.brew.sh/cask/odbc-manager)
   - [Download ODBC Manager](http://www.odbcmanager.net) and then double-click on the downloaded `.dmg` file to install it.
2. Start ODBC Manager.
3. Click the **Drivers** tab to verify that the ODBC driver is installed.
4. Click the **User DSN** or **System DSN** tab and then click **Add**.
5. Select **Databricks ODBC Driver** from the list of installed drivers and then click **OK**.
6. Enter a name for the DSN. Using the ODBC Manager keyword-value interface, add the following configuration settings:

   | Keyword | Value |
   | --- | --- |
   | `Driver` | The driver's full installation path. See [Download and install the Databricks ODBC Driver](<download.md>). |
   | `Host` | The **Server Hostname** value from your Azure Databricks compute resource. |
   | `Port` | `443` |
   | `HTTPPath` | The **HTTP Path** value from your Azure Databricks compute resource. |
   | `SSL` | `1` |
   | `ThriftTransport` | `2` |

   To get the **Server Hostname** and **HTTP Path** values, see [Compute settings for the Databricks ODBC Driver](<compute.md>). Add your [authentication settings](<authentication_fdbf89/_index.md>) and any special or advanced [driver capability settings](<capability.md>).
7. Click **OK** to finish creating the DSN.

To use your DSN with your target app, tool, client, SDK, or API, see [Technology partners](<../24_Technology_partners/integrations.md>) or your provider's documentation.

## Create an ODBC DSN with Linux

1. Install [unixODBC](http://www.unixodbc.org/).
2. Locate the `odbc.ini` driver configuration file that corresponds to `SYSTEM DATA SOURCES`:

   ```bash
   odbcinst -j
   ```
3. In a text editor, open the `odbc.ini` configuration file.
4. Create an `[ODBC Data Sources]` section:

   ```ini
   [ODBC Data Sources]
   Databricks=Databricks ODBC Connector
   ```
5. Create another section with the same name as your DSN as follows:

   ```ini
   [Databricks]
   Driver=<path-to-driver>
   Host=<server-hostname>
   Port=443
   HTTPPath=<http-path>
   SSL=1
   ThriftTransport=2
   <setting1>=<value1>
   <setting2>=<value2>
   <settingN>=<valueN>
   ```

   - To get the value for `<path-to-driver>`, see [Download and install the Databricks ODBC Driver](<download.md>).
   - To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks ODBC Driver](<compute.md>).
   - `<setting>=<value>` is one or more pairs of [authentication settings](<authentication_fdbf89/_index.md>) and any special or advanced [driver capability settings](<capability.md>) for your target Azure Databricks connection.

To use your DSN with your target app, tool, client, SDK, or API, see [Technology partners](<../24_Technology_partners/integrations.md>) or your provider's documentation.

## Next steps

- Write code to test your ODBC driver connection. See [Test the Databricks ODBC Driver](<testing_453d6a.md>).
- Alternatively, create a connection string without a DSN. See [Create an ODBC DSN-less connection string for the Databricks ODBC Driver](<dsn_less.md>).
- Customize driver behavior with special or advanced settings. See [Driver capability settings for the Databricks ODBC Driver](<capability.md>).
