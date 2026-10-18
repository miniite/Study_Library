---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/configure_load_test"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/configure-load-test"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a load test for custom model serving endpoints

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/configure-load-test)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure a load test. The example provides guidance on how to set up your environment and run a load test to optimize endpoint performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/configure-load-test](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/configure-load-test); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides a load test notebook example and covers setup requirements, authentication, cluster configuration, and step-by-step instructions for running load tests to optimize endpoint performance.

The information in this article and the example files get you started on how to configure a load test for your Model Serving endpoint on Databricks.

For more information about load testing and related concepts, see [Load testing for serving endpoints](<what_is_load_test.md>).

## Requirements

Download and import a copy of the following files and example notebook to your Databricks workspace:

- [input.json](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/load-test/input.json)
  - This file specifies the payload that is sent by all concurrent connections to your endpoint. If you're testing an endpoint which is senstive to the size of the payload, ensure the input payload is representative of how you expect the endpoint to be used. See  [Test the payload](#test) for more guidance.
- [fast-load-test.py](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/load-test/fast-load-test.py)
  - This script is used by the **Locust load test** notebook to validate authentication token and read the input.json file contents.

#### Locust load test notebook

[Get notebook](https://docs.databricks.com/notebooks/source/locust-load-test.html)

The above files and example notebook have been tested using the following cluster configuration:

- Single node cluster
- 15.4 LTS ML runtime
- Choose a CPU optimized instance. Databricks recommends an instance with at least 32 cores. Instances with more cores can generate higher queries or requests per second (RPS).

## Locust

[Locust](https://locust.io/) is an open source framework for load testing which is commonly used for evaluating production-grade endpoints. The locust framework allows you to modify various parameters, like number of client connections and how fast client connections spawn, while measuring your endpoint’s performance throughout the test. Locust is used for all of the example code as it standardizes and automates the approach.

Locust relies on CPU resources to run its tests. Depending on payload this facilitates roughly 4000 requests per second per CPU core. In the **Locust load test** notebook, the `--processes -1` flag has been set to allow Locust to auto-detect the number of CPU cores on your driver and fully utilize them.

Keep an eye on the Locust output. If Locust is being bottlenecked by the CPU, an output a message appears.

## Set up your environment

The guidance in this section is meant be completed outside of the **Locust load test** notebook.

### Endpoint configuration

The **Locust load test** notebook assumes your model is running on a CPU model serving endpoint. The calculations in this notebook assume you configured the following when you created your serving endpoint using the Serving UI. See [Create custom model serving endpoints](<create_manage_serving_endpoints/_index.md>).

- Start with a “Small” (endpoint concurrency of 4) CPU endpoint. When you create your endpoint, ensure it has both a minimum and maximum concurrency of 4
- Route optimization is enabled
- Scale to Zero is disabled

### Service principal setup

In order to interact with the route-optimized endpoint, the Locust test needs to be able to generate OAuth tokens with permissions to query the endpoint. Follow these steps to prepare authentication:

1. [Create a Databricks Service Principal](<../25_Administration/manage_service_principals/_index.md>)
2. Navigate to the Model Serving endpoint webpage, click “Permissions” and give the Service Principal “Can Query” level permissions.
3. [Create a databricks secret scope](<../26_Security_compliance/example_secret_workflow.md>) named with two keys:
   1. The ID of your Databricks service principal. For example: `service_principal_client_id`  .
   2. The client secret for the Databricks service principal. For example `service_principal_client_secret`.
4. Put the client ID and client Secret of your service principal into a [Databricks secret](<../26_Security_compliance/secrets/_index.md>).

## Notebook setup

The following sections describe how to set up your **Locust load test** notebook and the supporting files that you downloaded in the  [Requirements](#required).

### Configure variables

In your copy of the **Locust load test** notebook configure the following parameters:

| Parameter | Descriptions |
| --- | --- |
| `endpoint_name` | The name of your Databricks Model Serving endpoint. |
| `locust_run_time` | How long to run each individual load test. Many load tests are run, so a duration of 5-10 minutes is a good default. |
| `csv_output_prefix` | Locust load tests output CSV files of information and metrics. This string defines a prefix that is prepended to the CSV files. |
| `secret_scope_name` | The name of your Databricks secret scope which contains the service principal information. |

### Specify a payload

Specify your payload into the `input.json` file alongside the **Locust load test** notebooks.

To ensure the validity of the load test results, it is important to consider the payload that should be sent by the Locust clients. Choose a payload that accurately represents the type of payload that you plan to send in production. For example, if your model is a fraud detection model on credit card transactions which will be evaluated in real time, like one transaction per request, ensure your payload represents only one typical transaction.

### Test the payload

Test your payload by copying and pasting the full `input.json` data into the **Query** window on your Databricks Model Serving endpoint and ensuring your model is responding with the desired outputs.

To open the **Query** box for your endpoint:

1. Navigate to the **Serving UI** in your Databricks workspace.
2. Select the endpoint you want to use for load testing.
3. In the top rightmost corner, select the dropdown menu next to the **Use** button.
4. Select **Query**.

The model serving endpoint concurrency you need to achieve a certain percentile of latency scales linearly with the number of concurrent connections. This means you can test on a small endpoint and calculate the size endpoint you need in the end before performing a final test.

## Run the load test

After your endpoint, notebooks, and payload are configured, you can begin to step through the notebook execution.  
The notebook runs a very short 30 second duration load test against your endpoint to ensure the endpoint is online and responding.

You can run a series of load tests with different amounts of client side concurrency in the **Locust load test** notebook. After completing the series of load tests, there are cells in the notebook that print the content of any request failures or exceptions, and create a plot of latency percentiles against client concurrency.

You are presented with a table of results and must make a selection. Select the row which best meets your latency requirements, and input the applications desired RPS. The notebook takes this user-supplied information and responds with a recommendation of how to size your endpoint to meet your RPS and latency goals.

After updating your Model Serving endpoint configuration to match the recommendations of the notebook, you can run the final load test of the notebook to ensure that the endpoint is meeting both latency and RPS requirements.
