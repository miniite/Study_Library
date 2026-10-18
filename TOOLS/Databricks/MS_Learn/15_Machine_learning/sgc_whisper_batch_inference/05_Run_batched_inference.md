---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_whisper_batch_inference/05_Run_batched_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch speech-to-text with Whisper - Run batched inference

[← Transcribe a single sample](<04_Transcribe_a_single_sample.md>) · [overview ↑](<_index.md>) · section 5/5 of [Batch speech-to-text with Whisper](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Run batch speech-to-text with OpenAI Whisper large-v3-turbo on AI Runtime serverless GPUs, using efficient batched inference over audio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Transcribe all samples with a configurable `batch_size`. Batching lets the GPU process multiple audio clips in parallel, which improves throughput over sequential inference. This cell also times a sequential baseline for comparison.

```python
import time
import pandas as pd

_decoded = [decode_audio(ds[i]["audio"]) for i in range(len(ds))]
audio_inputs = [d["array"] for d in _decoded]
_sr = _decoded[0]["sampling_rate"]

# --- Sequential baseline ---
start = time.perf_counter()
seq_results = [
    whisper_pipe(a, generate_kwargs={"language": "en"}) for a in audio_inputs
]
seq_time = time.perf_counter() - start

# --- Batched inference ---
start = time.perf_counter()
batch_results = whisper_pipe(
    audio_inputs, batch_size=8, generate_kwargs={"language": "en"}
)
batch_time = time.perf_counter() - start

total_audio_sec = sum(
    len(a) / _sr for a in audio_inputs
)

print(f"Performance Comparison ({len(audio_inputs)} samples, {total_audio_sec:.1f}s total audio)")
print(f"   Sequential:  {seq_time:.2f}s  ({total_audio_sec/seq_time:.1f}x realtime)")
print(f"   Batched (8): {batch_time:.2f}s  ({total_audio_sec/batch_time:.1f}x realtime)")
print(f"   Speedup:     {seq_time/batch_time:.2f}x\n")

# --- Results table ---
rows = []
for i, res in enumerate(batch_results):
    duration = len(audio_inputs[i]) / _sr
    rows.append({
        "Sample": i + 1,
        "Duration (s)": round(duration, 1),
        "Transcription": res["text"].strip(),
        "Reference": ds[i]["text"],
    })

df = pd.DataFrame(rows)
display(df)
```

```output
Performance Comparison (73 samples, 481.0s total audio)
   Sequential:  16.02s  (30.0x realtime)
   Batched (8): 9.56s  (50.3x realtime)
   Speedup:     1.68x
```

## Summary

This notebook demonstrated:

- **Zero-setup GPU inference**: the AI Runtime environment ships with `torch`, `transformers`, and `datasets` pre-installed; no `%pip install` needed
- **Inline audio playback**: listen to samples directly in the notebook with `IPython.display.Audio`
- **Waveform & spectrogram visualization**: rendered with `matplotlib`, also pre-installed
- **Efficient batched inference**: using the `batch_size` parameter for GPU-parallel transcription
- **Whisper large-v3-turbo**: a fast, accurate model for production-grade speech-to-text

To adapt this for your own data, replace the HuggingFace dataset with audio files from a **Unity Catalog Volume** or cloud storage path.

## Example notebook

#### Batch speech-to-text with Whisper

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-whisper-batch-inference.html)
