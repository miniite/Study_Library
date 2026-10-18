---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference - Prerequisites

[← overview](<_index.md>) · [API operations →](<02_API_operations.md>) · section 1/7 of [Skills API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Set up a [governed schema for skills](<../govern_skills.md#set-up-a-schema>).
- Have the [required permissions for your operation](#api-operations).
- Install and authenticate the client you plan to use. The REST API has no version requirement; each tool and SDK has a minimum version:

  - [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install): v1.20.0 and above
  - [Python SDK](<../../23_Developers/sdk_python/_index.md>): `databricks-sdk` 0.142.0 and above
  - [Go SDK](<../../23_Developers/sdk_go/_index.md>): `databricks-sdk-go` v0.184.0 and above
  - [Go Modular SDK](https://pkg.go.dev/github.com/databricks/sdk-go/aigateway): `github.com/databricks/sdk-go/aigateway` v0.1.0 and above
  - [Java SDK](<../../23_Developers/sdk_java/_index.md>): `databricks-sdk-java` 0.157.0 and above
  - [JavaScript SDK](https://www.npmjs.com/package/@databricks/sdk-aigateway): `@databricks/sdk-aigateway` 0.23.0 and above

  SDK snippets assume an authenticated workspace client, `w`; Modular SDK snippets assume an authenticated Unity Gateway client, `c` in Go and `client` in JavaScript.
