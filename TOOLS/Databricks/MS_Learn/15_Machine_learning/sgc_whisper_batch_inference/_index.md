---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_whisper_batch_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch speech-to-text with Whisper

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference)

<!-- explainer:start -->
> **From Microsoft Learn** - Run batch speech-to-text with OpenAI Whisper large-v3-turbo on AI Runtime serverless GPUs, using efficient batched inference over audio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-whisper-batch-inference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-whisper-batch-inference.html)

Use OpenAI [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) to transcribe a batch of English speech recordings on an attached A10 AI Runtime. This notebook shows how to:

- Load the Whisper large-v3-turbo model with the Transformers pipeline.
- Build a batch of audio samples from the LibriSpeech test set.
- Visualize the waveform and spectrogram of each sample.
- Run batched transcription and compare its throughput with sequential inference.

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute + Import libraries](<01_Connect_to_serverless_GPU_compute.md>)
2. [Load and explore audio samples](<02_Load_and_explore_audio_samples.md>)
3. [Visualize the audio waveforms](<03_Visualize_the_audio_waveforms.md>)
4. [Transcribe a single sample](<04_Transcribe_a_single_sample.md>)
5. [Run batched inference](<05_Run_batched_inference.md>)
