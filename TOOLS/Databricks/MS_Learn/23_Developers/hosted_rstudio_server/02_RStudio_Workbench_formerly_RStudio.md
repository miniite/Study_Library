---
id: "TOOLS/Databricks/MS_Learn/23_Developers/hosted_rstudio_server/02_RStudio_Workbench_formerly_RStudio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Databricks-hosted RStudio Server - RStudio Workbench (formerly RStudio Server Pro)

[← RStudio Server Open Source (OS)](<01_RStudio_Server_Open_Source_OS.md>) · [RStudio Server FAQ →](<03_RStudio_Server_FAQ.md>) · section 2/4 of [Connect to a Databricks-hosted RStudio Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Databricks-hosted RStudio Server is deprecated. Learn about how you might be impacted and alternative solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server](https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section shows you how to set up and start using [RStudio Workbench](https://posit.co/products/enterprise/workbench/) (formerly RStudio Server Pro) on an Azure Databricks cluster. Depending on your license, RStudio Workbench might include RStudio Server Pro.

### Set up RStudio license server

To use RStudio Workbench on Azure Databricks, you need to convert your Pro License to a [floating license](https://docs.posit.co/ide/server-pro/latest/license_management/floating_licensing.html). For assistance, contact [help@rstudio.com](mailto:help@rstudio.com). When your license is converted, you must set up a [license server](https://www.rstudio.com/floating-license-servers/) for RStudio Workbench.

To set up a license server:

1. Launch a small instance on your cloud provider network; the license server daemon is lightweight.
2. Download and install the corresponding version of RStudio License Server on your instance, and start the service. For detailed instructions, see [RStudio Workbench Admin Guide](https://docs.rstudio.com/ide/server-pro/license_management/floating_licensing.html).
3. Verify that the license server port is open to Azure Databricks instances.

### Install RStudio Workbench

To set up RStudio Workbench on an Azure Databricks cluster, you must create an init script to install the RStudio Workbench binary package and configure it to use your license server for license lease.

Note

If you plan to install RStudio Workbench on a Databricks Runtime version that already includes RStudio Server Open Source Edition package, you need to first uninstall that package for installation to succeed.

The following is an example `.sh` file that you can store as an init script in a location such as in your home directory as a workspace file, in a Unity Catalog volume, or in object storage. For more information, see [Cluster-scoped init scripts](<../../18_Compute/cluster_scoped.md>). The script also performs additional authentication configurations that streamline integration with Azure Databricks.

Warning

Cluster-scoped init scripts on DBFS are end-of-life. Storing init scripts in DBFS exists in some workspaces to support legacy workloads and is not recommended. All init scripts stored in DBFS should be migrated. For migration instructions, see [Migrate init scripts from DBFS](<../../18_Compute/init_scripts.md#migrate>).

```bash
#!/bin/bash

set -euxo pipefail

if [[ $DB_IS_DRIVER = "TRUE" ]]; then
  sudo apt-get update
  sudo dpkg --purge rstudio-server # in case open source version is installed.
  sudo apt-get install -y gdebi-core alien

  ## Installing RStudio Workbench
  cd /tmp

  # You can find new releases at https://rstudio.com/products/rstudio/download-commercial/debian-ubuntu/.
  wget https://download2.rstudio.org/server/bionic/amd64/rstudio-workbench-2022.02.1-461.pro1-amd64.deb -O rstudio-workbench.deb
  sudo gdebi -n rstudio-workbench.deb

  ## Configuring authentication
  sudo echo 'auth-proxy=1' >> /etc/rstudio/rserver.conf
  sudo echo 'auth-proxy-user-header-rewrite=^(.*)$ $1' >> /etc/rstudio/rserver.conf
  sudo echo 'auth-proxy-sign-in-url=<domain>/login.html' >> /etc/rstudio/rserver.conf
  sudo echo 'admin-enabled=1' >> /etc/rstudio/rserver.conf
  sudo echo 'export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin' >> /etc/rstudio/rsession-profile

  # Enabling floating license
  sudo echo 'server-license-type=remote' >> /etc/rstudio/rserver.conf

  # Session configurations
  sudo echo 'session-rprofile-on-resume-default=1' >> /etc/rstudio/rsession.conf
  sudo echo 'allow-terminal-websockets=0' >> /etc/rstudio/rsession.conf

  sudo rstudio-server license-manager license-server <license-server-url>
  sudo rstudio-server restart || true
fi
```

1. Replace `<domain>` with your Azure Databricks URL and `<license-server-url>` with the URL of your floating license server.
2. Store this `.sh` file as an init script in a location such as in your home directory as a workspace file, in a Unity Catalog volume, or in object storage. For more information, see [Cluster-scoped init scripts](<../../18_Compute/cluster_scoped.md>).
3. Before launching a cluster, add this `.sh` file as an init script from the associated location. For instructions, see [Cluster-scoped init scripts](<../../18_Compute/cluster_scoped.md>).
4. Launch the cluster.

### Open RStudio Workbench

1. Open the cluster's details page.
2. Start the cluster, and click the **Apps** tab:

   ![Cluster Apps tab](<../../_media/rstudio_apps_ui_ae67ba_251c97.png>)
3. On the **Apps** tab, click the **Set up RStudio** button.
4. You do not need the one-time password. Click the **Open RStudio UI** link and it opens an authenticated RStudio Pro session for you.
5. From the RStudio UI, you can attach the `SparkR` package and set up a `SparkR` session to launch Spark jobs on your cluster.

   ```r
   library(SparkR)

   sparkR.session()

   # Query the first two rows of a table named "diamonds" in a
   # schema (database) named "default" and display the query result.
   df <- SparkR::sql("SELECT * FROM default.diamonds LIMIT 2")
   showDF(df)
   ```

   ![RStudio Pro session](<../../_media/rstudio_pro_session_ui_74ecb4_f2a8c8.png>)
6. You can also attach the [sparklyr](<../../22_Apache_Spark/sparklyr.md>) package and set up a Spark connection.

   ```r
   library(sparklyr)

   sc <- spark_connect(method = "databricks")

   # Query a table named "diamonds" and display the first two rows.
   df <- spark_read_table(sc = sc, name = "diamonds")
   print(x = df, n = 2)
   ```

   ![RStudio Pro sparklyr connection](<../../_media/rstudio_pro_session_ui_sparklyr_84e521_d124c6.png>)
