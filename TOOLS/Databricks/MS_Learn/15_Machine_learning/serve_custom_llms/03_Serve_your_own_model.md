---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_custom_llms/03_Serve_your_own_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve custom LLMs with Custom Model Serving - Serve your own model

[← Starter notebooks](<02_Starter_notebooks.md>) · [Create an endpoint →](<04_Create_an_endpoint.md>) · section 3/6 of [Serve custom LLMs with Custom Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Serve fine-tuned and open LLMs on Model Serving with vLLM. Test the model in a serverless GPU notebook, then deploy the same command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To serve another model, pick the starter notebook with the same task and the GPU your model needs. Change `MODEL_REPO_ID` and the flags in `vllm_command`, then run the notebook. Every notebook runs the following steps:

1. Download the model weights from Hugging Face, or get them from a training checkpoint.
2. Start vLLM in the notebook and query it.
3. Log the model with the vLLM command as its entrypoint, and register it to Unity Catalog as an [express deployment](<../express_deployments/_index.md>).
4. Create a serving endpoint, which starts the same command.
5. Query the endpoint with the OpenAI client, the Databricks SDK, or SQL `ai_query`.

In the following example, the model's `metadata` holds the task and the entrypoint:

```python
import mlflow
from mlflow.pyfunc.model import ChatCompletionResponse, ChatModel

# The endpoint runs the entrypoint and never calls predict, but MLflow needs a model class to log.
class Placeholder(ChatModel):
    def predict(self, context, messages, params):
        return ChatCompletionResponse.from_dict({"choices": []})

model_info = mlflow.pyfunc.log_model(
    name="my-model",
    python_model=Placeholder(),
    artifacts={"model_dir": "my-model"},  # the weights folder, which --model names
    metadata={
        "task": "llm/v1/chat",
        "entrypoint": (
            "python -u -m vllm.entrypoints.openai.api_server "
            "--model my-model --served-model-name my-model "
            "--host 0.0.0.0 --port 8080 --max-model-len 16384"
        ),
    },
)
mlflow.register_model(model_info.model_uri, "<catalog>.<schema>.my_model", env_pack="databricks_model_serving")
```

### Serve a fine-tuned model

Fine-tune a model on [AI Runtime](<../ai_runtime.md>) and serve it from the same notebook. For an example, see [Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B](<../sgc_finetune_qwen3_5_0_8b/_index.md>). The tutorial fine-tunes Qwen3.5-0.8B on a single H100, compares answers before and after training, and serves the fine-tuned model.

### Supported tasks

The `task` in the model's metadata sets the API the endpoint serves. Your server must expose the OpenAI-compatible API for that task. Other tasks, such as `llm/v1/completions`, aren't supported. The following table lists the supported tasks.

| `task` | Model type | Query with |
| --- | --- | --- |
| `llm/v1/chat` | Chat models, including vision-language models | `chat.completions` |
| `llm/v1/embeddings` | Embedding models | `embeddings` |
| `llm/v1/audio/transcriptions` | Speech-to-text models | `audio.transcriptions` |
| `llm/v1/audio/translations` | Speech-to-English translation models | `audio.translations` |

### Choose a GPU

Azure Databricks recommends developing on the same GPU that you serve on, so the settings you test are the settings you deploy. The following table lists the GPUs for custom LLM serving.

| `workload_type` | GPU | Notes |
| --- | --- | --- |
| `GPU_SMALL` | 1x T4 (16 GB) | Models up to about 5B parameters. |
| `GPU_LARGE` | 1x A100 (80 GB) | Large models. Generally available. |
| `GPU_LARGE_RTX` | 1x RTX PRO 6000 (96 GB) | More memory and speed than A100. Available in `southeastasia` and `westus2`. |

### Common issues

The following issues are the most common when you change a notebook:

- The download fails in `/Workspace`, which doesn't accept multi-GB files. Download the weights to local disk, as the starter notebooks do.
- The local server doesn't start. Serverless GPU notebooks allow only ports 3000 to 3999, so test on one of those. Only the entrypoint uses port 8080, and it must otherwise match the command you tested.
- The endpoint can't find the weights. The entrypoint runs in the model's artifacts folder, so `--model` must name the weights folder you logged.
- An embedding model doesn't serve embeddings. Start vLLM with `--runner pooling`.
- Registration fails with `TimeoutError('Timed out after 0:05:00')` while uploading `model_version.tar` or `model_environment.tar`. Upgrade to `databricks-sdk` 0.102.0 or above and register the model again.
