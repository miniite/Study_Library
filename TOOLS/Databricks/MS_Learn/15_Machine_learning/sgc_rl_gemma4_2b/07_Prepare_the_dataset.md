---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_rl_gemma4_2b/07_Prepare_the_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reinforcement learning of Gemma4-2B - Prepare the dataset

[← Define reward functions](<06_Define_reward_functions.md>) · [overview ↑](<_index.md>) · section 7/7 of [Reinforcement learning of Gemma4-2B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Post-train the Gemma4-2B language model with Group Relative Policy Optimization (GRPO) on AI Runtime (serverless GPU) using Unsloth and Low-Rank Adaptation (LoRA) on a single H100.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-rl-gemma4-2b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create the training dataset.

```python
from datasets import Dataset

dataset = Dataset.from_list([
    {
        "prompt": [{"role": "user", "content": prompt.strip()}],
        "answer": 0,
    }
] * 1000)

maximum_length = len(tokenizer.apply_chat_template(
    [{"role": "user", "content": prompt.strip()}],
    add_generation_prompt = True
))

print(f"Maximum prompt length: {maximum_length}")
print("\nDataset sample:")
print(dataset[0])
```

### Train the model

Configure the GRPO trainer. For other supported algorithms and configuration options, see the [Unsloth reinforcement learning documentation](https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide).

```python
# Leave room for the prompt (plus 1 token safety margin)
max_completion_length = max_seq_length - (maximum_length + 1)

from trl import GRPOConfig, GRPOTrainer
training_args = GRPOConfig(
    temperature = 1.0,
    learning_rate = 5e-5,
    weight_decay = 0.001,
    warmup_ratio = 0.1,
    lr_scheduler_type = "linear",
    optim = "adamw_8bit",
    logging_steps = 1,
    per_device_train_batch_size = 1,
    gradient_accumulation_steps = 2, # Increase to 4 for smoother training
    num_generations = 2, # Decrease if out of memory
    max_completion_length = max_completion_length,
    # num_train_epochs = 1, # Set to 1 for a full training run
    max_steps = 60,
    save_steps = 100,
    report_to = "none", # Can use Weights & Biases, TrackIO
    output_dir = "outputs",
    epsilon = 0.2,
    epsilon_high = 0.28, # one sided
    delta = 1.5, # two sided
    loss_type = 'bnpo',
    mask_truncated_completions = True
    # For optional training + evaluation
    # fp16_full_eval = True,
    # per_device_eval_batch_size = 4,
    # eval_accumulation_steps = 1,
    # eval_strategy = "steps",
    # eval_steps = 1,
)
```

Run the trainer and monitor the `reward` column. The configured 60-step run is a short demonstration, so reward values can remain low or fluctuate throughout training.

| Step | Training Loss | reward | reward\_std | completion\_length | kl |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.000000 | 0.125000 | 0.000000 | 200.000000 | 0.000000 |
| 2 | 0.000000 | 0.072375 | 0.248112 | 200.000000 | 0.000000 |
| 3 | 0.000000 | -0.079000 | 0.163776 | 182.500000 | 0.000005 |

```python
# For optional training + evaluation
# new_dataset = dataset.train_test_split(test_size = 0.01)

trainer = GRPOTrainer(
    model = model,
    processing_class = tokenizer,
    reward_funcs = [
        function_works,
        no_cheating,
        strategy_succeeds,
    ],
    args = training_args,
    train_dataset = dataset,

    # For optional training + evaluation
    # train_dataset = new_dataset["train"],
    # eval_dataset = new_dataset["test"],
)
```

Start the 60-step training run:

```python
trainer.train()
```

Save the trained LoRA adapters:

```python
model.save_pretrained("gemma_4_lora")  # Local saving
tokenizer.save_pretrained("gemma_4_lora")
```

Verify that the LoRA adapter weights are nonzero:

```python
from safetensors import safe_open

tensors = {}
with safe_open("gemma_4_lora/adapter_model.safetensors", framework = "pt") as f:
    # Verify both A and B are non zero
    for key in f.keys():
        tensor = f.get_tensor(key)
        n_zeros = (tensor == 0).sum() / tensor.numel()
        assert(n_zeros.item() != tensor.numel())
```

## Run inference

Generate a response with the trained model:

```python
text = tokenizer.apply_chat_template(
    [{"role": "user", "content": prompt.strip()}],
    tokenize = False,
    add_generation_prompt = True,
)

from transformers import TextStreamer

_ = model.generate(
    **tokenizer(images = None,text = text, return_tensors = "pt").to("cuda"),
    temperature = 1.0,
    max_new_tokens = 512,
    streamer = TextStreamer(tokenizer, skip_prompt = False),
)
```

## Next steps

Now that you've post-trained Gemma4-2B with GRPO, you can:

- **Deploy the model**: [Deploy custom models](<../serve_custom_llms/_index.md>)
- **Explore more post-training examples**: [Post-training OSS models (LLMs)](<../gpu_llms.md>)
- **Optimize serverless GPU usage**: [Best practices for AI Runtime](<../tracking_observability/_index.md>)
- **Troubleshoot issues**: [Troubleshoot issues on AI Runtime](<../guides.md>)

## Example notebook

#### Reinforcement learning of Gemma4-2B

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-rl-gemma4-2b.html)
