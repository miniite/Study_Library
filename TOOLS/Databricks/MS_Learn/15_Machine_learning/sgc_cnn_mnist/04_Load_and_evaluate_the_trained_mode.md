---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_cnn_mnist/04_Load_and_evaluate_the_trained_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Image classification using convolutional neural networks - Load and evaluate the trained model

[← Train the model on a single GPU](<03_Train_the_model_on_a_single_GPU.md>) · [overview ↑](<_index.md>) · section 4/4 of [Image classification using convolutional neural networks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Train a Convolutional Neural Network (CNN) for image classification using PyTorch and the MNIST dataset on Databricks AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-cnn-mnist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After training, you can load the model from the checkpoint and evaluate its performance on the test dataset.

The following cell defines a `test` function that:

- Loads the model state from the Unity Catalog Volume checkpoint
- Downloads the MNIST test dataset
- Evaluates the model on test data
- Calculates and displays the average test loss

```python
def test():
  # Load model state from checkpoint using dcp
  model = Net()
  optimizer = optim.SGD(model.parameters(), lr=0.001, momentum=momentum)
  app_state = AppState(model, optimizer)
  state_dict = { "app": app_state }
  dcp.load(state_dict, checkpoint_id=CHECKPOINT_DIR)
  model.eval()

  device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
  model.to(device)
  test_dataset = datasets.MNIST(
    'data',
    train=False,
    download=True,
    transform=transforms.Compose([transforms.ToTensor(), transforms.Normalize((0.1307,), (0.3081,))]))
  data_loader = torch.utils.data.DataLoader(test_dataset)

  test_loss = 0
  for data, target in data_loader:
      data, target = data.to(device), target.to(device)
      output = model(data)
      test_loss += F.nll_loss(output, target)

  test_loss /= len(data_loader.dataset)
  print("Average test loss: {}".format(test_loss.item()))
```

### Run the evaluation

The following cell executes the `test` function to evaluate the trained model on the MNIST test dataset. A lower test loss indicates better model performance.

```python
test()
```

## Conclusion

Congratulations! You've successfully trained an image classification model using serverless GPU compute. You learned how to:

- Configure and connect to serverless GPU compute
- Define a convolutional neural network architecture
- Train a model with PyTorch and log metrics to MLflow
- Save model checkpoints to Unity Catalog Volumes
- Load and evaluate a trained model

### Disconnect from GPU compute

To avoid unnecessary GPU usage, manually disconnect from your GPU:

1. Select **Connected** at the top of the notebook
2. Hover over **Serverless**
3. Select **Terminate** from the dropdown menu
4. Select **Confirm** to terminate

**Note**: If you don't manually disconnect, your connection auto-terminates after 60 minutes of inactivity.

## Next steps

Explore these resources to learn more about machine learning on Databricks:

- [Best practices for serverless GPU compute](<../tracking_observability/_index.md>)
- [Troubleshoot issues on serverless GPU compute](<../guides.md>)
- [Multi-GPU and multi-node distributed training](<../gpu_distributed_training.md>)
- [MLflow tracking](<../tracking/_index.md>)
- [Train models with PyTorch](<../pytorch.md>)

## Example notebook

#### Image classification using convolutional neural networks

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-cnn-mnist.html)
