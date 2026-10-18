---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/11_Model_deployment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Model deployment

[← Deployment checkpoint](<10_Deployment_checkpoint.md>) · [AI Gateway inference tables →](<12_AI_Gateway_inference_tables.md>) · section 11/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deploy to Model Serving endpoint with AI Gateway and inference table logging.

```python
# Check deployment approval from cell 35
if 'PROCEED_WITH_DEPLOYMENT' not in dir() or not PROCEED_WITH_DEPLOYMENT:
    print("\n" + "="*60)
    print("⚠️  DEPLOYMENT SKIPPED - NOT APPROVED")
    print("="*60)
    print("\n[Reason]")
    print("   PROCEED_WITH_DEPLOYMENT flag is not set to True")
    print("\n[To Enable Deployment]")
    print("   1. Set 'Proceed with Deployment' widget to 'true' (top of notebook)")
    print("   2. Re-run cell 35 (checkpoint) and this cell")
    print("\n" + "="*60)
else:
    # Deployment approved - proceed with endpoint creation
    from databricks.sdk import WorkspaceClient
    from databricks.sdk.service.serving import (
        ServedEntityInput,
        EndpointCoreConfigInput,
        AiGatewayConfig,
        AiGatewayInferenceTableConfig
    )
    from mlflow.tracking import MlflowClient
    import time

    w = WorkspaceClient()
    client = MlflowClient()

    # Get latest model version (use widget parameter)
    if 'registered_model_name' not in dir():
        registered_model_name = f"{catalog_name}.{schema_name}.{model_name}"

    model_versions = client.search_model_versions(
        f"name='{registered_model_name}'"
    )
    if not model_versions:
        raise ValueError(f"No model versions found for {registered_model_name}. Run training cell to register the model.")

    # Unity Catalog does not support order_by; sort versions in Python instead
    model_versions = sorted(model_versions, key=lambda mv: int(mv.version), reverse=True)
    model_version = model_versions[0].version  # latest version (sorted DESC)

    # Derive endpoint name from model name
    model_name_only = registered_model_name.split('.')[-1]
    endpoint_name = f"{model_name_only}_endpoint"

    print("=" * 60)
    print("CREATING MODEL SERVING ENDPOINT")
    print("=" * 60)

    print(f"\nEndpoint configuration:")
    print(f"   Name: {endpoint_name}")
    print(f"   Model: {registered_model_name}")
    print(f"   Version: {model_version}")
    print(f"   Workload size: Small")
    print(f"   Scale to zero: Enabled")
    print(f"   AI Gateway: Enabled with inference tables")
    print(f"   Inference table: {catalog_name}.{schema_name}.{endpoint_name}_payload")
    print()

    try:
        # Check if endpoint already exists
        endpoint_exists = False
        needs_update = True
        needs_ai_gateway_update = False

        try:
            existing_endpoint = w.serving_endpoints.get(endpoint_name)
            endpoint_exists = True
            print(f"[INFO] Endpoint '{endpoint_name}' already exists")

            # Check if endpoint is currently being updated
            if existing_endpoint.state.config_update.value != "NOT_UPDATING":
                print(f"[INFO] Endpoint is currently being updated (status: {existing_endpoint.state.config_update.value})")
                print(f"   Checking status briefly (will timeout after 2 minutes)...\n")

                # Brief check for current update status
                max_wait_time = 120  # Only wait 2 minutes
                poll_interval = 10
                elapsed_time = 0

                while elapsed_time < max_wait_time:
                    endpoint = w.serving_endpoints.get(endpoint_name)

                    if endpoint.state.config_update.value == "NOT_UPDATING":
                        print(f"\n[OK] Current update completed (took {elapsed_time}s)")
                        existing_endpoint = endpoint
                        break
                    elif endpoint.state.config_update.value == "UPDATE_FAILED":
                        print(f"\n[WARNING] Current update failed")
                        existing_endpoint = endpoint
                        break
                    else:
                        if elapsed_time % 30 == 0:
                            print(f"   Status: {endpoint.state.config_update.value} ({elapsed_time}s elapsed)")
                        time.sleep(poll_interval)
                        elapsed_time += poll_interval

                if elapsed_time >= max_wait_time:
                    print(f"\n[INFO] Endpoint update still in progress after {max_wait_time}s")
                    print(f"   This cell will complete now to avoid blocking")
                    print(f"\n[NEXT STEP]")
                    print(f"   1. Wait a few minutes for the update to complete")
                    print(f"   2. Re-run this cell to check status")
                    print(f"   3. Once ready, proceed to testing")

                    # Get final status and exit
                    endpoint = w.serving_endpoints.get(endpoint_name)
                    workspace_url = spark.conf.get("spark.databricks.workspaceUrl")
                    endpoint_url = f"https://{workspace_url}/ml/endpoints/{endpoint_name}"

                    print(f"\n[View Endpoint]")
                    print(f"   {endpoint_url}")
                    print(f"\n[Current Status]")
                    print(f"   - Config State: {endpoint.state.config_update.value}")
                    print(f"   - Ready State: {endpoint.state.ready.value}")

                    # Exit early - don't proceed to update logic
                    raise SystemExit("Endpoint update in progress - cell completed to avoid blocking")

            # Check if it's already serving the same model version
            current_config = existing_endpoint.config
            if current_config and current_config.served_entities:
                current_entity = current_config.served_entities[0]
                current_model = current_entity.entity_name
                current_version = current_entity.entity_version

                if current_model == registered_model_name and current_version == str(model_version):
                    print(f"   Already serving {registered_model_name} version {model_version}")
                    print(f"   No model update needed")
                    needs_update = False

                    # Check if AI Gateway inference tables are enabled
                    ai_gateway = existing_endpoint.ai_gateway
                    if ai_gateway and ai_gateway.inference_table_config and ai_gateway.inference_table_config.enabled:
                        print(f"   AI Gateway inference tables already enabled")
                        print(f"   No AI Gateway update needed\n")
                    else:
                        print(f"   AI Gateway inference tables not enabled")
                        print(f"   Will enable AI Gateway\n")
                        needs_ai_gateway_update = True
                else:
                    print(f"   Currently serving: {current_model} v{current_version}")
                    print(f"   Updating to: {registered_model_name} v{model_version}")
                    print(f"   Note: AI Gateway must be configured separately for updates\n")
                    needs_ai_gateway_update = True
        except Exception as e:
            if "does not exist" in str(e).lower() or "RESOURCE_DOES_NOT_EXIST" in str(e):
                print(f"[INFO] Endpoint '{endpoint_name}' does not exist")
                print(f"   Creating new endpoint with AI Gateway enabled...\n")
            else:
                raise

        # Create/update endpoint if needed
        if needs_update:
            if endpoint_exists:
                # Update existing endpoint using SDK method
                # Note: update_config() doesn't support ai_gateway parameter
                w.serving_endpoints.update_config(
                    name=endpoint_name,
                    served_entities=[
                        ServedEntityInput(
                            entity_name=registered_model_name,
                            entity_version=str(model_version),
                            workload_size="Small",
                            scale_to_zero_enabled=True
                        )
                    ]
                )
                print(f"[OK] Endpoint update submitted")
            else:
                # Create new endpoint with AI Gateway enabled using SDK method
                w.serving_endpoints.create(
                    name=endpoint_name,
                    config=EndpointCoreConfigInput(
                        name=endpoint_name,
                        served_entities=[
                            ServedEntityInput(
                                entity_name=registered_model_name,
                                entity_version=str(model_version),
                                workload_size="Small",
                                scale_to_zero_enabled=True
                            )
                        ]
                    ),
                    ai_gateway=AiGatewayConfig(
                        inference_table_config=AiGatewayInferenceTableConfig(
                            catalog_name=catalog_name,
                            schema_name=schema_name,
                            table_name_prefix=endpoint_name,
                            enabled=True
                        )
                    )
                )
                print(f"[OK] Endpoint creation submitted (with AI Gateway enabled)")

            # Brief initial wait with shorter timeout to avoid stuck state
            print(f"\n[INFO] Checking initial status (endpoint provisioning may take 10-20+ minutes)...")
            max_wait_time = 120  # Only wait 2 minutes here
            poll_interval = 10   # Check every 10 seconds
            elapsed_time = 0

            while elapsed_time < max_wait_time:
                endpoint = w.serving_endpoints.get(endpoint_name)

                if endpoint.state.config_update.value == "NOT_UPDATING" and endpoint.state.ready.value == "READY":
                    print(f"\n[OK] Endpoint is ready! (took {elapsed_time}s)")
                    break
                elif endpoint.state.config_update.value == "UPDATE_FAILED":
                    print(f"\n[ERROR] Endpoint update failed!")
                    print(f"   Check the endpoint UI for error details")
                    break
                else:
                    if elapsed_time % 30 == 0:  # Print status every 30 seconds
                        print(f"   Status: {endpoint.state.config_update.value} ({elapsed_time}s elapsed)")
                    time.sleep(poll_interval)
                    elapsed_time += poll_interval

            if elapsed_time >= max_wait_time:
                print(f"\n[INFO] Endpoint is still initializing (this may take several more minutes)")
                print(f"   This cell will complete now to avoid blocking")
                print(f"\n[NEXT STEP]")
                print(f"   1. Wait for endpoint to finish provisioning (check UI)")
                print(f"   2. Re-run this cell to verify status")
                if needs_ai_gateway_update:
                    print(f"   3. Once ready, run 'Enable AI Gateway Inference Tables' cell")
                else:
                    print(f"   3. Once ready, proceed to testing")

        # Enable AI Gateway if needed (for existing endpoints that were updated)
        if needs_ai_gateway_update and endpoint_exists:
            print(f"\n[INFO] Enabling AI Gateway inference tables...")

            # First verify endpoint is ready
            endpoint = w.serving_endpoints.get(endpoint_name)
            if endpoint.state.ready.value != "READY":
                print(f"[WARNING] Endpoint not ready yet (status: {endpoint.state.ready.value})")
                print(f"   Run 'Enable AI Gateway Inference Tables' cell once endpoint is ready")
            else:
                # Enable AI Gateway (table will be created automatically by AI Gateway)
                w.serving_endpoints.put_ai_gateway(
                    name=endpoint_name,
                    inference_table_config=AiGatewayInferenceTableConfig(
                        catalog_name=catalog_name,
                        schema_name=schema_name,
                        table_name_prefix=endpoint_name,
                        enabled=True
                    )
                )
                print(f"[OK] AI Gateway configuration submitted")

                # Brief wait for configuration
                time.sleep(5)
                max_wait = 60
                elapsed = 0
                while elapsed < max_wait:
                    endpoint = w.serving_endpoints.get(endpoint_name)
                    if endpoint.state.config_update.value == "NOT_UPDATING":
                        break
                    time.sleep(5)
                    elapsed += 5

        # Get final status
        endpoint = w.serving_endpoints.get(endpoint_name)

        # Get workspace URL for link
        workspace_url = spark.conf.get("spark.databricks.workspaceUrl")
        endpoint_url = f"https://{workspace_url}/ml/endpoints/{endpoint_name}"

        print("\n" + "=" * 60)
        if endpoint.state.config_update.value == "NOT_UPDATING" and endpoint.state.ready.value == "READY":
            print("[OK] SERVING ENDPOINT READY")
        else:
            print("[INFO] SERVING ENDPOINT INITIALIZING")
        print("=" * 60)
        print(f"\n[Endpoint Details]")
        print(f"   - Name: {endpoint_name}")
        print(f"   - Model: {registered_model_name} (v{model_version})")
        print(f"   - Config State: {endpoint.state.config_update.value}")
        print(f"   - Ready State: {endpoint.state.ready.value}")

        # Check AI Gateway status
        if endpoint.ai_gateway and endpoint.ai_gateway.inference_table_config:
            ai_config = endpoint.ai_gateway.inference_table_config
            if ai_config.enabled:
                print(f"   - AI Gateway: Enabled")
                print(f"   - Inference Table: {ai_config.catalog_name}.{ai_config.schema_name}.{ai_config.table_name_prefix}_payload")
            else:
                print(f"   - AI Gateway: Disabled")
        else:
            print(f"   - AI Gateway: Not configured")

        print(f"\n[View Endpoint]")
        print(f"   {endpoint_url}")

        if endpoint.state.config_update.value == "NOT_UPDATING" and endpoint.state.ready.value == "READY":
            if endpoint.ai_gateway and endpoint.ai_gateway.inference_table_config and endpoint.ai_gateway.inference_table_config.enabled:
                print(f"\n[Next Step]")
                print(f"   Run 'Test Deployed Endpoint' cell")
            else:
                print(f"\n[Next Step]")
                print(f"   Run 'Enable AI Gateway Inference Tables' cell")
        else:
            print(f"\n[Next Step]")
            print(f"   Wait for endpoint to be ready, then re-run this cell")

    except SystemExit as e:
        # Clean exit when endpoint is still updating
        print(f"\n[INFO] Cell completed (endpoint update in progress)")
    except Exception as e:
        print(f"[ERROR] Failed to create/update endpoint: {e}")
        import traceback
        traceback.print_exc()
```
