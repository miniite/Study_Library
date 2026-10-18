---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_cnn_mnist/03_Train_the_model_on_a_single_GPU"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Image classification using convolutional neural networks - Train the model on a single GPU

[← Define the convolutional neural network](<02_Define_the_convolutional_neural_ne.md>) · [Load and evaluate the trained model →](<04_Load_and_evaluate_the_trained_mode.md>) · section 3/4 of [Image classification using convolutional neural networks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Train a Convolutional Neural Network (CNN) for image classification using PyTorch and the MNIST dataset on Databricks AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following cell defines the main training function that:

- Loads the MNIST training dataset
- Initializes the model and optimizer
- Trains the model for the specified number of epochs
- Saves checkpoints to the Unity Catalog Volume after each epoch
- Logs metrics to MLflow for experiment tracking

```python
import mlflow
import torch.optim as optim
from torchvision import datasets, transforms

def train(learning_rate):

  with mlflow.start_run() as run:
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

    train_dataset = datasets.MNIST(
      'data',
      train=True,
      download=True,
      transform=transforms.Compose([transforms.ToTensor(), transforms.Normalize((0.1307,), (0.3081,))]))
    data_loader = torch.utils.data.DataLoader(train_dataset, batch_size=batch_size, shuffle=True)

    model = Net().to(device)
    optimizer = optim.SGD(model.parameters(), lr=learning_rate, momentum=momentum)
    with torch.no_grad():
      input_example, _ = next(iter(data_loader))
      output_example = model(input_example.to(device))

    for epoch in range(1, num_epochs + 1):
      train_one_epoch(model, device, data_loader, optimizer, epoch)

      state_dict = { "app": AppState(model, optimizer) }
      dcp.save(state_dict, checkpoint_id=CHECKPOINT_DIR)
      print(f"saved checkpoint to {CHECKPOINT_DIR}")
```

### Run the training function

The following cell executes the `train` function with a learning rate of 0.001. The training process will:

- Download the MNIST dataset (if not already cached)
- Train the model for 5 epochs
- Display training progress and loss values
- Save model checkpoints to the Unity Catalog Volume
- Log metrics to MLflow

Training typically takes a few minutes on an A10G GPU.

```python
train(learning_rate = 0.001)
```
