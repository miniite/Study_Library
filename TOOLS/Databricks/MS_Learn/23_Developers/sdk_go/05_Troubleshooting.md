---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_go/05_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Go - Troubleshooting

[← Examples](<04_Examples.md>) · [overview ↑](<_index.md>) · section 5/5 of [Databricks SDK for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use the Databricks SDK for Go to automate Azure Databricks operations using Go.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes solutions to common issues with the Databricks SDK for Go.

To report issues or any other feedback, create a [GitHub issue for the Databricks SDK for Go](https://github.com/databricks/databricks-sdk-go/issues).

### Error: Unable to parse response

If you receive the following error when attempting to use the Databricks SDK for Go, it almost always indicates an issue with your authentication configuration.

```
Error: unable to parse response. This is likely a bug in the Databricks SDK for Go or the underlying REST API.
```

If you encounter this error, verify the following:

- Ensure your Databricks host is set correctly.
- Confirm that the authentication method has the required permissions for the API operation you are trying to perform.
- If you are behind a corporate firewall, ensure it is not blocking or redirecting API traffic.

A common cause of this error is private link redirecting the SDK to a login page, which the SDK cannot process. This usually happens when trying to access a private link-enabled workspace configured with no public internet access from a different network than the VPC endpoint belongs to.

For more details, see:

- [Databricks unified authentication](<../unified_auth.md>)

- [Configure classic compute plane private connectivity to Azure Databricks](<../../26_Security_compliance/private_link_standard/_index.md>).

## Additional resources

For more information, see:

- Databricks SDK for Go [README](https://github.com/databricks/databricks-sdk-go/blob/main/README.md)
- Databricks SDK for Go [API reference](https://pkg.go.dev/github.com/databricks/databricks-sdk-go)
- [Additional code examples](https://github.com/databricks/databricks-sdk-go/tree/main/examples)
- [Logging](https://github.com/databricks/databricks-sdk-go#logging)
- [Testing](https://github.com/databricks/databricks-sdk-go#testing)
- [Long running operations](https://github.com/databricks/databricks-sdk-go#long-running-operations)
- [Paginated responses](https://github.com/databricks/databricks-sdk-go#paginated-responses)
