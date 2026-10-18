---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_rooms/04_Clean_Rooms_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks Clean Rooms? - Clean Rooms FAQ

[← How does Clean Rooms ensure a no-trust environment?](<03_How_does_Clean_Rooms_ensure_a_no_t.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [What is Azure Databricks Clean Rooms?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to use Clean Rooms, a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are frequently asked questions about clean rooms.

### How is my data managed in a clean room?

The central clean room is managed by Azure Databricks. In the central clean room:

- Neither party has admin privileges.
- Only metadata is visible to all parties.
- Each party can add data to the central clean room.
- Clean rooms use OpenSharing to share data securely to the clean room, but not between participants. See [What is OpenSharing?](<../opensharing/_index.md>).

### How is my data kept private?

Central clean rooms run in an isolated, Databricks-managed serverless compute plane hosted in a cloud provider region that the clean room creator chooses.

Clean rooms provide:

- **Code approval:** The clean room creator and collaborators can share tables and volumes with the central clean room but can only run notebooks uploaded by the other party. You can review the code added by the other party before approving. If you run a notebook added by another party, you implicitly approve the code.
- **Version control:** Clean rooms notebooks have version control to ensure that all parties can only run fully-approved notebooks. Only the most recent version of a notebook can be run. You can use the clean rooms system table to see which version of the notebook was run and monitor any changes made.

- **Restricted access:** When you create a clean room, you can use serverless egress control to manage outbound network connections. If you restrict access from your clean room, access to unauthorized storage is blocked. See [What is serverless egress control?](<../../26_Security_compliance/network_policies.md>).

To learn more about security and the serverless compute plane, see [Serverless compute plane networking](<../../26_Security_compliance/serverless_network_security.md>).

### How are actions recorded?

Clean room actions taken by you or your collaborators are recorded in the clean room events system table. These records include detailed metadata about the specific action taken. See [Clean room events system table reference](<../../25_Administration/clean_rooms/_index.md>).

Clean room actions are also recorded in your account's audit log under the service `clean-room`. See [Clean Rooms events](<../../25_Administration/audit_logs_05dc40/_index.md>).

When a collaborator modifies permissions on a clean room securable within their metastore, these changes are recorded in their audit logs under the `unityCatalog` service.

### How does billing work?

To learn more about Databricks Clean Rooms pricing, see [link](https://www.databricks.com/product/pricing/clean-rooms).
