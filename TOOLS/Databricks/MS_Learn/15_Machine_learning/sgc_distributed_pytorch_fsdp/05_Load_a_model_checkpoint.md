---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_distributed_pytorch_fsdp/05_Load_a_model_checkpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training using PyTorch FSDP on serverless GPU compute - Load a model checkpoint

[← Define the distributed training function](<04_Define_the_distributed_training_fu.md>) · [overview ↑](<_index.md>) · section 5/5 of [Distributed training using PyTorch FSDP on serverless GPU compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Train Transformer models using PyTorch FSDP distributed training on AI Runtime (serverless GPU) to shard model parameters across multiple GPUs efficiently.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-pytorch-fsdp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section demonstrates how to load a saved checkpoint for inference or continued training. The checkpoint contains the model weights and optimizer state saved during training.

Note that when loading checkpoints outside of a distributed training context (no process group initialized), PyTorch's distributed checkpoint API automatically disables collective operations and loads the checkpoint on a single device.

```python
def run_checkpoint_load_example():
    # create the non FSDP-wrapped toy model
    model = SimpleTransformer(input_dim=512, num_layers=4, num_classes=10)
    optimizer = optim.AdamW(model.parameters(), lr=0.001, weight_decay=0.01)
    state_dict = { 'app': AppState(model, optimizer)}

    # print(state_dict)
    # since no progress group is initialized, DCP will disable any collectives.
    dcp.load(
        state_dict=state_dict,
        checkpoint_id=f'{CHECKPOINT_DIR}/step0',
    )
    model.load_state_dict(state_dict['app'].state_dict()['model'])

run_checkpoint_load_example()
```

## Next steps

Now that you've learned how to use PyTorch FSDP for distributed training on serverless GPU compute, explore these resources to learn more:

- [Multi-GPU and multi-node distributed training](<../gpu_distributed_training.md>) - Learn about different distributed training strategies
- [Best practices for serverless GPU compute](<../tracking_observability/_index.md>) - Optimize your GPU workloads
- [Troubleshoot issues on serverless GPU compute](<../guides.md>) - Common issues and solutions
- [PyTorch FSDP documentation](https://pytorch.org/docs/stable/fsdp.html) - Deep dive into FSDP features and configuration

## Example notebook

#### Distributed training using PyTorch FSDP on serverless GPU compute

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-distributed-pytorch-fsdp.html)
