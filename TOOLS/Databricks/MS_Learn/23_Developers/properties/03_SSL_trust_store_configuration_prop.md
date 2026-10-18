---
id: "TOOLS/Databricks/MS_Learn/23_Developers/properties/03_SSL_trust_store_configuration_prop"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported connection properties - SSL trust store configuration properties

[← Connection and proxy properties](<02_Connection_and_proxy_properties.md>) · [Retry strategy properties →](<04_Retry_strategy_properties.md>) · section 3/8 of [Supported connection properties](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Discover the connection properties supported by the Databricks JDBC Driver, version 3 and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following SSL trust store configuration properties are supported by the [Databricks JDBC Driver](<../jdbc_oss.md>). Properties are case insensitive.

| Property | Default value | Description |
| --- | --- | --- |
| `AcceptUndeterminedRevocation` | `0` | If set to `1`, accepts certificates with undetermined revocation status when certificate revocation checking is enabled. |
| `AllowSelfSignedCerts` | `0` | If set to `1`, the driver allows connections to servers with self-signed SSL certificates. |
| `CheckCertRevocation` | `1` | Whether the driver checks SSL certificate revocation. Set to `0` to accept revoked certificates. |
| `SSL` | `1` | Whether the connector communicates with the Spark server through an SSL-enabled socket. |
| `SSLKeyStore` | `null` | The path to the SSL key store file for client certificate authentication. By default, server-only TLS authentication is performed so a client certificate is not required. |
| `SSLKeyStorePwd` | `null` | The password for the SSL key store file. |
| `SSLKeyStoreType` | `JKS` | The type of the SSL key store. Valid values are `JKS`, `PKCS12`, `JCEKS`, `DKS` and `PKCS11`. |
| `SSLTrustStore` | `null` | The path to the trust store file for SSL certificate validation. |
| `SSLTrustStorePassword` | `null` | The password for the trust store file, if it is password-protected. |
| `SSLTrustStoreType` | `JKS` | The type of the trust store, for example, JKS or PKCS12. If not specified, the driver defaults to JKS trust store. Valid types are `JKS`, `PKCS12`, and `BCFKS`. |
| `UseSystemTrustStore` | `0` | If set to `1`, the driver uses the system's default trust store for SSL certificate verification. |

### Trust store types

The JDBC driver supports the following SSL modes and trust store types.

**Self-signed certificate mode**

To use self-signed certificate mode, set the connection property `AllowSelfSignedCerts=1`. This mode uses a trust-all socket factory that accepts any certificate.

**Custom trust store**

To use a custom trust store, specify a custom trust store file in the `SSLTrustStore` connection property. This trust store is loaded directly from the specified path and uses the certificates for SSL certificate validation. It can be in JKS, PKCS12, or other supported formats.

You must specify the following additional connection properties:

- `SSLTrustStore`: Path to the trust store file
- `SSLTrustStorePassword`: Password for the trust store (if needed)
- `SSLTrustStoreType`: Type of trust store (optional, defaults to JKS if not specified)

**Java system property trust store**

To use the system property trust store, set `UseSystemTrustStore=1` and make sure that you do not specify a custom trust store. Instead, specify a trust store using the Java system property `javax.net.ssl.trustStore`. This property is set at the JVM level using the `-D` flag, for example:

```
java -Djavax.net.ssl.trustStore=/path/to/truststore.jks -Djavax.net.ssl.trustStorePassword=changeit ...
```

The JDBC driver first checks for the Java system property `javax.net.ssl.trustStore`. If it is set, it uses this trust store file instead of the JDK's default. If no system property is set, uses the JDK's default trust store (cacerts), which is ocated at `$JAVA_HOME/lib/security/cacerts` or similar path.

**JDK default trust store (cacerts)**

The JDK comes with a built-in trust store called *cacerts* which contains certificates from well-known Certificate Authorities, which allows verification of certificates issued by those CAs. This trust store is typically located at `$JAVA_HOME/lib/security/cacerts` with a default password "changeit" or "changeme".

To use the JDK default trust store, set `UseSystemTrustStore=1` and make sure that you do not specify a custom trust store or a Java system property trust store. If a trust store is also specified using the Java system property `javax.net.ssl.trustStore`, it is ignored, which ensures the driver only uses certificates from the default JDK trust store.

#### Trust store order of precedence

The driver uses the following order of precedence to determine which trust store to use:

1. The custom trust store specified in the `SSLTrustStore` connection property
2. The trust store specified in the Java system property `javax.net.ssl.trustStore` (when `UseSystemTrustStore=1`)
3. The JDK's default trust store (cacerts)

### Security recommendations

To keep your connection secure, Databricks recommends the following:

- For production environments:

  - Do not use self-signed certificate mode (`AllowSelfSignedCerts=1`).
  - Use official CA-signed certificates.
  - Use `UseSystemTrustStore=1` unless you need a custom trust store.
- For custom trust stores:

  - Use when connecting to servers with certificates not in the default trust store.
  - Ensure the trust store contains the complete certificate chain.
  - Protect trust store files with appropriate permissions.
