---
id: "TOOLS/Databricks/MS_Learn/23_Developers/download"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/download"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Download and install the Databricks ODBC Driver

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/download)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to download and install the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/download](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/download); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

As of February 2026, new versions of the ODBC driver are being released by Databricks and the driver has been renamed to Databricks ODBC Driver. To migrate from the legacy Simba Spark ODBC driver, see the [migration guide](<migration.md>).

Review the [JDBC ODBC driver license](https://databricks.com/jdbc-odbc-driver-license) before you install the driver.

Some tools require separate ODBC driver installation (like Tableau Desktop), while others include the driver (like recent Power BI Desktop releases). If installation isn't required, find more information in  [Additional resources](#additional-resources).

## Databricks ODBC Driver

To download and install the Databricks ODBC Driver:

1. Go to the [Databricks ODBC Driver download page](https://www.databricks.com/spark/odbc-drivers-download).
2. Select your operating system.
3. Download and run the installer.

The driver installs to:

- Windows 64-bit: `C:\Program Files\Databricks ODBC Driver`
- Windows 32-bit: `C:\Program Files (x86)\Databricks ODBC Driver`
- macOS: `/Library/databricks/databricksodbc`
- Linux: `/opt/databricks/databricksodbc`

## Simba Spark ODBC Driver (legacy)

Important

The Simba Spark ODBC Driver is [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver#platform-feature-lifecycle). It is still available and usable, but Databricks recommends using the Databricks ODBC Driver instead.

To download the legacy Simba Spark ODBC Driver, go to the [ODBC Drivers archive](https://www.databricks.com/spark/odbc-drivers-archive). Before downloading the driver, you must sign in to your Azure Databricks account.

If you use Databricks on Azure Government, you must contact your account team to receive access to the driver.

### Windows

1. Go to [All ODBC Driver Versions - Windows](https://www.databricks.com/spark/odbc-drivers-archive#windows).
2. Choose 32-bit or 64-bit for your system architecture.
3. Extract the downloaded `.zip` file.
4. Run the `.msi` installer.

The driver installs to `C:\Program Files\Simba Spark ODBC Driver`.

### MacOS

1. Go to [All ODBC Driver Versions - Mac OS](https://www.databricks.com/spark/odbc-drivers-archive#mac).
2. Choose 32-bit for the latest version.
3. Extract the downloaded `.zip` file.
4. Run the `.dmg` installer.

The driver installs to `/Library/simba/spark`.

### Linux

1. Go to the download page for your package manager:

   - [rpm packages](https://www.databricks.com/spark/odbc-drivers-archive#linux)
   - [deb packages](https://www.databricks.com/spark/odbc-drivers-archive#linux-deb)
2. Choose 32-bit or 64-bit for your system architecture.
3. Extract the downloaded `.zip` file.
4. Install the package:

   **RPM:**

   ```bash
   sudo yum --nogpgcheck localinstall simbaspark_<version>.rpm
   ```

   **DEB:**

   ```bash
   sudo dpkg -i simbaspark_<version>.deb
   ```

The driver installs to `/opt/simba/spark`.

## Additional resources

Configure your Databricks connection:

- [Compute settings for the Databricks ODBC Driver](<compute.md>)
- [Authentication settings for the Databricks ODBC Driver](<authentication_fdbf89/_index.md>)
- [Driver capability settings for the Databricks ODBC Driver](<capability.md>)
- [Create an ODBC DSN for the Databricks ODBC Driver](<dsn.md>)
- [Create an ODBC DSN-less connection string for the Databricks ODBC Driver](<dsn_less.md>)

For more information, see the Databricks ODBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-odbc-installation-guide/Content/ODBC/db/intro.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-odbc-connector-install-and-configuration-guide.pdf)).
