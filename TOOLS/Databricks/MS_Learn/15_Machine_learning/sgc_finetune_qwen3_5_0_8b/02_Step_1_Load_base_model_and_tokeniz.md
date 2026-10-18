---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_5_0_8b/02_Step_1_Load_base_model_and_tokeniz"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B - Step 1: Load base model and tokenizer

[← Connect to serverless GPU compute + Configuration](<01_Connect_to_serverless_GPU_compute.md>) · [Step 2: Baseline inference (pre-SFT) →](<03_Step_2_Baseline_inference_pre_SFT.md>) · section 2/9 of [Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Fine-tune the Qwen3.5-0.8B language model on AI Runtime (serverless GPU) with TRL supervised fine-tuning, then serve it behind a vLLM Model Serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Load the pre-trained **Qwen3.5-0.8B-Base** checkpoint from Hugging Face Hub.

- **Architecture:** Qwen3 (decoder-only transformer, ~0.8B parameters)
- **"Base" checkpoint:** no instruction-tuning applied yet. This is the model to fine-tune below.
- The model is moved to GPU immediately after loading for faster inference and training

```python
# Qwen3.5-0.8B-Base: ~0.8B parameter decoder-only model.
# "Base" = no instruction-tuning yet; this is the checkpoint fine-tuned below.
model_name = "Qwen/Qwen3.5-0.8B-Base"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)
```

```python
# Move all model weights to the GPU for faster inference and training.
model.to("cuda")
```

### Configure tokenizer

Base checkpoints ship without a chat template. Define a minimal `System / User / Assistant` Jinja template so the tokenizer can correctly format prompts for single-turn and multi-turn conversations. Set `pad_token = eos_token` because the base vocabulary has no dedicated padding token.

```python
# Base checkpoints ship without a chat template.
# Define a minimal System / User / Assistant Jinja template so the tokenizer
# can format both single-turn and multi-turn conversations correctly.
if not tokenizer.chat_template:
    print("No chat template — applying default template")
    tokenizer.chat_template = """{% for message in messages %}
            {% if message['role'] == 'system' %}System: {{ message['content'] }}\n
            {% elif message['role'] == 'user' %}User: {{ message['content'] }}\n
            {% elif message['role'] == 'assistant' %}Assistant: {{ message['content'] }} <|endoftext|>
            {% endif %}
            {% endfor %}"""

# Set pad_token = eos_token because the base vocabulary has no dedicated pad token.
if not tokenizer.pad_token:
    print("No pad token — using eos_token as pad_token")
    tokenizer.pad_token = tokenizer.eos_token
```

```python
print(tokenizer.chat_template[0:100])
print(tokenizer.pad_token)
```
