---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_whisper_batch_inference/01_Connect_to_serverless_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch speech-to-text with Whisper - Connect to serverless GPU compute + Import libraries

[← overview](<_index.md>) · [Load and explore audio samples →](<02_Load_and_explore_audio_samples.md>) · section 1/5 of [Batch speech-to-text with Whisper](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Run batch speech-to-text with OpenAI Whisper large-v3-turbo on AI Runtime serverless GPUs, using efficient batched inference over audio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Connect to serverless GPU compute

1. From the notebook compute selector, select **Serverless GPU**.
2. In the **Environment** panel, select the **A10** accelerator and the **AI v6** environment.
3. Click **Apply**, then confirm the environment.

The Whisper model and the LibriSpeech sample dataset are public and do not require Hugging Face authentication.

The AI environment includes the PyTorch, Transformers, and Hugging Face Datasets packages used in this notebook, so no package installation is required. This cell imports them and confirms that a GPU is attached.

```python
import torch
import transformers
import datasets

print(f"Environment")
print(f"   PyTorch:      {torch.__version__}")
print(f"   Transformers: {transformers.__version__}")
print(f"   Datasets:     {datasets.__version__}")
print(f"\nGPU")
print(f"   Available:    {torch.cuda.is_available()}")
if torch.cuda.is_available():
    print(f"   Device:       {torch.cuda.get_device_name(0)}")
    mem_gb = torch.cuda.get_device_properties(0).total_memory / 1e9
    print(f"   Memory:       {mem_gb:.1f} GB")
```

```output
Environment
   PyTorch:      2.11.0+cu130
   Transformers: 5.8.1
   Datasets:     4.8.5

GPU
   Available:    True
   Device:       NVIDIA A10G
   Memory:       23.7 GB
```

## Load the Whisper model

Load [`openai/whisper-large-v3-turbo`](https://huggingface.co/openai/whisper-large-v3-turbo), a distilled 809M-parameter model that delivers near-state-of-the-art accuracy at faster inference speed. The Transformers pipeline handles feature extraction, tokenization, and decoding in a single call.

```python
from transformers import pipeline
import torch

whisper_pipe = pipeline(
    "automatic-speech-recognition",
    model="openai/whisper-large-v3-turbo",
    torch_dtype=torch.float16,
    device="cuda",
)
print(f"Model loaded on {whisper_pipe.device}")
```

```output
Model loaded on cuda
```
