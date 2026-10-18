---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_timeouts/05_Other_timeouts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug model serving timeouts - Other timeouts

[← Client-side timeouts: Third party client APIs](<04_Client_side_timeouts_Third_party_c.md>) · [overview ↑](<_index.md>) · section 5/5 of [Debug model serving timeouts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about the different types of model serving timeouts that might occur when using Model Serving and how to debug them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Idle endpoints warming up

If an endpoint is [scaled to 0](<../create_manage_serving_endpoints/_index.md>) and it receives a request that warms it up, it could potentially lead to a client-side timeout if it takes too long to warm up. This can be a cause of timeouts in pipelines that leverage steps like calls to provisioned throughput endpoints or AI Search indices, as mentioned above.

### Connection timeout

Connection timeouts are related to the time a client waits to establish a connection with the server. If the connection is not established within this time, the client cancels the attempt. It's important to be aware of the clients used in your model pipeline and check the service logs and inference tables of the Model Serving endpoint for any connection timeouts. The messaging varies by service.

- For example, a [SocketTimeout](https://kb.databricks.com/dbsql/job-timeout-when-connecting-to-a-sql-endpoint-over-jdbc) (for a service reading/writing to a SQL endpoint over a JDBC connection) may look like the following:
  - `jdbc:spark://<server-hostname>:443;HttpPath=<http-path>;TransportMode=http;SSL=1[;property=value[;property=value]];SocketTimeout=300`
- To find these, look for error messages containing the term ***"timed out"*** or ***"timeout"***.

### Rate limits

Multiple requests made over the rate limit of an endpoint might lead to failure for additional requests. See [Resource and payload limits](<../model_serving_limits.md#resource-and-payload-limits>) for rate limits based on endpoint types. For third party clients, Databricks recommends that you review the documentation of the third party client you are using.
