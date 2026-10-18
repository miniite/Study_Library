---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_model_serving_uc_logs/01_Requirements_Step_1_Instrument_you"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Persist custom model serving data to Unity Catalog - Requirements + Step 1: Instrument your model code

[← overview](<_index.md>) · [Step 2: Prepare the Unity Catalog destination →](<02_Step_2_Prepare_the_Unity_Catalog_d.md>) · section 1/5 of [Persist custom model serving data to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Configure endpoint telemetry for Databricks Custom Model Serving endpoints to persist logs, traces, and metrics to Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Your workspace must be enabled for Unity Catalog. Default storage is not supported.
- You must have `USE CATALOG`, `USE SCHEMA`, `CREATE TABLE`, and `MODIFY` permissions on the destination Unity Catalog catalog and schema where the logs are stored.
- An existing [custom model serving endpoint](<../custom_models/_index.md>) or [agent serving endpoint](<../../13_Develop_agents/deploy_agent/_index.md>), or permissions to create one.
- Your workspace must be in a supported region:

  - `canadacentral`
  - `westus`
  - `westus2`
  - `southcentralus`
  - `eastus`
  - `eastus2`
  - `centralus`
  - `northcentralus`
  - `swedencentral`
  - `westeurope`
  - `northeurope`
  - `uksouth`
  - `australiaeast`
  - `southeastasia`

Add instrumentation to your model code to capture telemetry.

1. Add application logging to your model. Endpoint telemetry automatically captures standard Python `logging` output. No OpenTelemetry SDK instrumentation is required for basic logging.

   ```python
   import logging

   class MyCustomModel(mlflow.pyfunc.PythonModel):
       def predict(self, context, model_input):
           # This log will be persisted to the <prefix>_otel_logs table
           logging.warning("Received inference request")

           try:
               # Your model logic here
               result = model_input * 2
               return result
           except Exception as e:
               # Error logs are also captured with severity 'ERROR'
               logging.error(f"Inference failed: {e}")
               raise e
   ```

   The root logging level is set to `WARNING`. See [Troubleshooting](#troubleshooting) to change the logging level.
2. (Optional) Instrument custom metrics and traces with OpenTelemetry. To capture custom metrics and traces beyond basic logging, add OpenTelemetry SDK instrumentation to your model. Expand the following section for a complete example that shows how to create counters, record spans, and attach custom attributes.

   ![Brackets square icon.](<../../_media/bracketssquareicon_839c8a_dbd622.svg>) **Example: Custom metrics, spans, and model logging with OpenTelemetry**

   Note

   Due to limitations in model serialization, you must write your model to a separate file before logging to avoid errors, as shown below using `%%writefile return_input_model.py`.

   ```python
   %%writefile return_input_model.py
   import os

   import mlflow
   from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter
   from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
   from opentelemetry.metrics import get_meter, set_meter_provider
   from opentelemetry.sdk.metrics import MeterProvider
   from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
   from opentelemetry.sdk.resources import Resource
   from opentelemetry.sdk.trace import TracerProvider
   from opentelemetry.sdk.trace.export import BatchSpanProcessor
   from opentelemetry.trace import get_tracer, set_tracer_provider

   # highlight-start
   # ---- OTel initialization (per-worker) ----
   resource = Resource.create({
       "worker.pid": str(os.getpid()),
   })

   otlp_trace_exporter = OTLPSpanExporter()
   tracer_provider = TracerProvider(resource=resource)
   tracer_provider.add_span_processor(BatchSpanProcessor(otlp_trace_exporter))
   set_tracer_provider(tracer_provider)

   otlp_metric_exporter = OTLPMetricExporter()
   metric_reader = PeriodicExportingMetricReader(otlp_metric_exporter)
   meter_provider = MeterProvider(metric_readers=[metric_reader], resource=resource)
   set_meter_provider(meter_provider)

   _tracer = get_tracer(__name__)
   _meter = get_meter(__name__)
   _prediction_counter = _meter.create_counter(
       name="prediction_count",
       description="Number of predictions made",
       unit="1"
   )
   # highlight-end

   class ReturnInputModel(mlflow.pyfunc.PythonModel):
       def load_context(self, context):
           # highlight-start
           self.tracer = _tracer
           self.prediction_counter = _prediction_counter
           # highlight-end

       def predict(self, context, model_input):
           # highlight-next-line
           with self.tracer.start_as_current_span("ReturnInputModel.predict") as span:
               # highlight-next-line
               span.set_attribute("input_shape", str(model_input.shape))
               # highlight-next-line
               span.set_attribute("input_columns", str(list(model_input.columns)))
               # highlight-next-line
               self.prediction_counter.add(1)
               return model_input

   mlflow.models.set_model(ReturnInputModel())
   ```
3. Log and register the model.

   ```python
   import pandas as pd
   import mlflow
   from mlflow.models import infer_signature

   # Prepare tabular input/output for signature (pyfunc expects DataFrame)
   input_df = pd.DataFrame({"inputs": ["hello world"]})
   output_df = input_df.copy()  # model returns input unchanged

   # Log the model with OpenTelemetry dependencies (using code-based logging to avoid serialization issues)
   with mlflow.start_run():
       signature = infer_signature(input_df, output_df)

       model_info = mlflow.pyfunc.log_model(
           name="model",
           python_model="return_input_model.py",
           signature=signature,
           input_example=input_df,
           pip_requirements=[
               "mlflow==3.1",
               # highlight-next-line
               "opentelemetry-sdk",
               # highlight-next-line
               "opentelemetry-exporter-otlp-proto-http",
           ],
       )

   # Register with express deployment environment packing
   # Use Unity Catalog name: catalog.schema.model_name
   registered = mlflow.register_model(
       model_info.model_uri,
       MODEL_NAME,
       env_pack="databricks_model_serving"
   )
   ```
