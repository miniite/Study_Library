---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training/05_Full_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks - Full example

[← Coming from TorchDistributor](<04_Coming_from_TorchDistributor.md>) · [Data loading →](<06_Data_loading.md>) · section 5/7 of [Distributed training in notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example trains a multilayer perceptron (MLP) model on 8 H100 GPUs from a notebook.

1. Set up your model and define utility functions.

   ```python
   # Define the model
   import os
   import torch
   import torch.distributed as dist
   import torch.nn as nn

   def setup():
       torch.cuda.set_device(int(os.environ["LOCAL_RANK"]))
       dist.init_process_group("nccl")

   def cleanup():
       dist.destroy_process_group()

   class SimpleMLP(nn.Module):
       def __init__(self, input_dim=10, hidden_dim=64, output_dim=1):
           super().__init__()
           self.net = nn.Sequential(
               nn.Linear(input_dim, hidden_dim),
               nn.ReLU(),
               nn.Dropout(0.2),
               nn.Linear(hidden_dim, hidden_dim),
               nn.ReLU(),
               nn.Dropout(0.2),
               nn.Linear(hidden_dim, output_dim)
           )

       def forward(self, x):
           return self.net(x)
   ```
2. Import the `distributed` decorator from the AI Runtime SDK.

   ```python
   from databricks.air import distributed
   ```
3. Wrap the model training code in a function and decorate the function with the `@distributed` decorator. The decorated function is the entrypoint for distributed execution, so define all training logic, data loading, and model initialization inside it.

   ```python
   @distributed()
   def run_train(num_epochs: int, batch_size: int) -> None:
       import mlflow
       import torch.optim as optim
       from torch.nn.parallel import DistributedDataParallel as DDP
       from torch.utils.data import DataLoader, DistributedSampler, TensorDataset

       # 1. Set up multi-GPU environment
       setup()
       device = torch.device(f"cuda:{int(os.environ['LOCAL_RANK'])}")

       # 2. Apply the Torch distributed data parallel (DDP) library for data-parallel training.
       model = SimpleMLP().to(device)
       model = DDP(model, device_ids=[device])

       # 3. Create and load dataset.
       x = torch.randn(5000, 10)
       y = torch.randn(5000, 1)

       dataset = TensorDataset(x, y)
       sampler = DistributedSampler(dataset)
       dataloader = DataLoader(dataset, sampler=sampler, batch_size=batch_size)

       # 4. Define the training loop.
       optimizer = optim.Adam(model.parameters(), lr=0.001)
       loss_fn = nn.MSELoss()

       for epoch in range(num_epochs):
           sampler.set_epoch(epoch)
           model.train()
           total_loss = 0.0
           for step, (xb, yb) in enumerate(dataloader):
               xb, yb = xb.to(device), yb.to(device)
               optimizer.zero_grad()
               loss = loss_fn(model(xb), yb)
               # Log loss to MLflow metric
               mlflow.log_metric("loss", loss.item(), step=step)

               loss.backward()
               optimizer.step()
               total_loss += loss.item() * xb.size(0)

           mlflow.log_metric("total_loss", total_loss)
           print(f"Total loss for epoch {epoch}: {total_loss}")

       cleanup()
   ```
4. Run the distributed training by calling the distributed function with user-defined arguments.

   ```python
   run_train.distributed(num_epochs=3, batch_size=1)
   ```
5. When executed, an MLflow run link is generated in the notebook cell output. Click the MLflow run link or find it in the **Experiment** panel to see the run results. For details on customizing experiment names, tracking metrics, and resuming runs, see [Experiment tracking and observability](<../tracking_observability/_index.md>).
