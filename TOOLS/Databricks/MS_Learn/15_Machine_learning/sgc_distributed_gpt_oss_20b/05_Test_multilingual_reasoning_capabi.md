---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_distributed_gpt_oss_20b/05_Test_multilingual_reasoning_capabi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed fine-tuning of OpenAI gpt-oss-20b - Test multilingual reasoning capabilities

[← Check registration parameter](<04_Check_registration_parameter.md>) · [overview ↑](<_index.md>) · section 5/5 of [Distributed fine-tuning of OpenAI gpt-oss-20b](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Fine-tune OpenAI's gpt-oss-20b model using distributed training on AI Runtime (serverless GPU) for large language model customization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The fine-tuned model has been trained on the Multilingual-Thinking dataset, which includes chain-of-thought reasoning in multiple languages.

The following cell demonstrates this capability by:

- Setting the reasoning language to German
- Providing a prompt in Spanish ("What is the capital of Australia?")
- Observing that the model's internal reasoning is performed in German

```python
REASONING_LANGUAGE = "German"
SYSTEM_PROMPT = f"reasoning language: {REASONING_LANGUAGE}"
USER_PROMPT = "¿Cuál es el capital de Australia?"  # Spanish for "What is the capital of Australia?"

messages = [
    {"role": "system", "content": SYSTEM_PROMPT},
    {"role": "user", "content": USER_PROMPT},
]

input_ids = tokenizer.apply_chat_template(
    messages,
    add_generation_prompt=True,
    return_tensors="pt",
).to(merged_model.device)

gen_kwargs = {"max_new_tokens": 512, "do_sample": True, "temperature": 0.6, "top_p": None, "top_k": None}

output_ids = merged_model.generate(**input_ids, **gen_kwargs)
response = tokenizer.batch_decode(output_ids)[0]
print(response)
```

## Next steps

Now that you've fine-tuned and tested your model, you can:

- **Deploy the model**: [Serve models with Model Serving](<../model_serving/_index.md>)
- **Learn more about distributed training**: [Multi-GPU and multi-node distributed training](<../gpu_distributed_training.md>)
- **Optimize serverless GPU usage**: [Best practices for Serverless GPU compute](<../tracking_observability/_index.md>)
- **Troubleshoot issues**: [Troubleshoot issues on serverless GPU compute](<../guides.md>)
- **Learn about OpenAI's gpt-oss**: [OpenAI fine-tuning cookbook](https://cookbook.openai.com/articles/gpt-oss/fine-tune-transfomers)

## Example notebook

#### Distributed fine-tuning of OpenAI gpt-oss-20b

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-distributed-gpt-oss-20b.html)
