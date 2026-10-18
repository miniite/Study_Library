---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_hdfs/07_Use_Kerberos_authentication_for_th"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-hdfs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from the HDFS server using Azure Data Factory or Synapse Analytics - Use Kerberos authentication for the HDFS connector

[← Use DistCp to copy data from HDFS](<06_Use_DistCp_to_copy_data_from_HDFS.md>) · [Legacy models →](<08_Legacy_models.md>) · section 7/8 of [Copy data from the HDFS server using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to copy data from a cloud or on-premises HDFS source to supported sink data stores by using Copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-hdfs](https://learn.microsoft.com/en-us/azure/data-factory/connector-hdfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two options for setting up the on-premises environment to use Kerberos authentication for the HDFS connector. You can choose the one that better fits your situation.
* Option 1: [Join a self-hosted integration runtime machine in the Kerberos realm](#kerberos-join-realm)
* Option 2: [Enable mutual trust between the Windows domain and the Kerberos realm](#kerberos-mutual-trust)

For either option, make sure you turn on webhdfs for Hadoop cluster:

1. Create the HTTP principal and keytab for webhdfs.

    > **Important**
    > The HTTP Kerberos principal must start with "**HTTP/**" according to Kerberos HTTP SPNEGO specification. Learn more from [here](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/WebHDFS.html#HDFS_Configuration_Options).

    ```bash
    Kadmin> addprinc -randkey HTTP/<namenode hostname>@<REALM.COM>
    Kadmin> ktadd -k /etc/security/keytab/spnego.service.keytab HTTP/<namenode hostname>@<REALM.COM>
    ```

2. HDFS configuration options: add the following three properties in `hdfs-site.xml`.
    ```xml
    <property>
        <name>dfs.webhdfs.enabled</name>
        <value>true</value>
    </property>
    <property>
        <name>dfs.web.authentication.kerberos.principal</name>
        <value>HTTP/_HOST@<REALM.COM></value>
    </property>
    <property>
        <name>dfs.web.authentication.kerberos.keytab</name>
        <value>/etc/security/keytab/spnego.service.keytab</value>
    </property>
    ```

### <a id="kerberos-join-realm"></a> Option 1: Join a self-hosted integration runtime machine in the Kerberos realm

#### Requirements

* The self-hosted integration runtime machine needs to join the Kerberos realm and can’t join any Windows domain.

#### How to configure

**On the KDC server:**

Create a principal, and specify the password.

> **Important**
> The username shouldn't contain the hostname.

```bash
Kadmin> addprinc <username>@<REALM.COM>
```

**On the self-hosted integration runtime machine:**

1.	Run the Ksetup utility to configure the Kerberos Key Distribution Center (KDC) server and realm.

    The machine must be configured as a member of a workgroup, because a Kerberos realm is different from a Windows domain. You can achieve this configuration by setting the Kerberos realm and adding a KDC server by running the following commands. Replace *REALM.COM* with your own realm name.

    ```cmd
    C:> Ksetup /setdomain REALM.COM
    C:> Ksetup /addkdc REALM.COM <your_kdc_server_address>
    ```

	After you run these commands, restart the machine.

2.	Verify the configuration with the `Ksetup` command. The output should be like:

    ```cmd
    C:> Ksetup
    default realm = REALM.COM (external)
    REALM.com:
        kdc = <your_kdc_server_address>
    ```

**In your data factory or Synapse workspace:**

* Configure the HDFS connector by using Windows authentication together with your Kerberos principal name and password to connect to the HDFS data source. For configuration details, check the [HDFS linked service properties](#linked-service-properties) section.

### <a id="kerberos-mutual-trust"></a> Option 2: Enable mutual trust between the Windows domain and the Kerberos realm

#### Requirements

*	The self-hosted integration runtime machine must join a Windows domain.
*	You need permission to update the domain controller's settings.

#### How to configure

> **Note**
> Replace REALM.COM and AD.COM in the following tutorial with your own realm name and domain controller.

**On the KDC server:**

1. Edit the KDC configuration in the *krb5.conf* file to let KDC trust the Windows domain by referring to the following configuration template. By default, the configuration is located at */etc/krb5.conf*.

   ```config
   [logging]
    default = FILE:/var/log/krb5libs.log
    kdc = FILE:/var/log/krb5kdc.log
    admin_server = FILE:/var/log/kadmind.log
            
   [libdefaults]
    default_realm = REALM.COM
    dns_lookup_realm = false
    dns_lookup_kdc = false
    ticket_lifetime = 24h
    renew_lifetime = 7d
    forwardable = true
            
   [realms]
    REALM.COM = {
     kdc = node.REALM.COM
     admin_server = node.REALM.COM
    }
   AD.COM = {
    kdc = windc.ad.com
    admin_server = windc.ad.com
   }
            
   [domain_realm]
    .REALM.COM = REALM.COM
    REALM.COM = REALM.COM
    .ad.com = AD.COM
    ad.com = AD.COM
            
   [capaths]
    AD.COM = {
     REALM.COM = .
    }
    ```

   After you configure the file, restart the KDC service.

2. Prepare a principal named *krbtgt/REALM.COM\@AD.COM* in the KDC server with the following command:

    ```cmd
    Kadmin> addprinc krbtgt/REALM.COM@AD.COM
    ```

3. In the *hadoop.security.auth_to_local* HDFS service configuration file, add `RULE:[1:$1@$0](https://learn.microsoft.com/en-us/azure/data-factory/.*/@AD.COM)s/\@.*//`.

**On the domain controller:**

1.	Run the following `Ksetup` commands to add a realm entry:

    ```cmd
    C:> Ksetup /addkdc REALM.COM <your_kdc_server_address>
    C:> ksetup /addhosttorealmmap HDFS-service-FQDN REALM.COM
    ```

2.	Establish trust from the Windows domain to the Kerberos realm. [password] is the password for the principal *krbtgt/REALM.COM\@AD.COM*.

    ```cmd
    C:> netdom trust REALM.COM /Domain: AD.COM /add /realm /password:[password]
    ```

3.	Select the encryption algorithm that's used in Kerberos.

    a. Select **Server Manager** > **Group Policy Management** > **Domain** > **Group Policy Objects** > **Default or Active Domain Policy**, and then select **Edit**.

    b. On the **Group Policy Management Editor** pane, select **Computer Configuration** > **Policies** > **Windows Settings** > **Security Settings** > **Local Policies** > **Security Options**, and then configure **Network security: Configure Encryption types allowed for Kerberos**.

    c. Select the encryption algorithm you want to use when you connect to the KDC server. You can select all the options.

    ![Screenshot of the &quot;Network security: Configure encryption types allowed for Kerberos&quot; pane](<../../_media/config_encryption_types_for_kerberos_753963.png>)

    d. Use the `Ksetup` command to specify the encryption algorithm to be used on the specified realm.

    ```cmd
    C:> ksetup /SetEncTypeAttr REALM.COM DES-CBC-CRC DES-CBC-MD5 RC4-HMAC-MD5 AES128-CTS-HMAC-SHA1-96 AES256-CTS-HMAC-SHA1-96
    ```

4.	Create the mapping between the domain account and the Kerberos principal, so that you can use the Kerberos principal in the Windows domain.

    a. Select **Administrative tools** > **Active Directory Users and Computers**.

    b. Configure advanced features by selecting **View** > **Advanced Features**.

    c. On the **Advanced Features** pane, right-click the account to which you want to create mappings and, on the **Name Mappings** pane, select the **Kerberos Names** tab.

    d. Add a principal from the realm.

       ![Screenshot of the &quot;Security Identity Mapping&quot; pane](<../../_media/map_security_identity_ac35b5.png>)

**On the self-hosted integration runtime machine:**

* Run the following `Ksetup` commands to add a realm entry.

   ```cmd
   C:> Ksetup /addkdc REALM.COM <your_kdc_server_address>
   C:> ksetup /addhosttorealmmap HDFS-service-FQDN REALM.COM
   ```

**In your data factory or Synapse workspace:**

* Configure the HDFS connector by using Windows authentication together with either your domain account or Kerberos principal to connect to the HDFS data source. For configuration details, see the [HDFS linked service properties](#linked-service-properties) section.

## Lookup activity properties

For information about Lookup activity properties, see [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

## Delete activity properties

For information about Delete activity properties, see [Delete activity](<../delete_activity/_index.md>).
