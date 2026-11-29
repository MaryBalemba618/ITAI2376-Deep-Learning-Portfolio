# Diffusion midterm results

My notebook trained on a GPU with 48,000 training examples and 12,000 validation examples from Fashion-MNIST's training set.

| Setting | Value |
| --- | --- |
| Epochs | 30 |
| Batch size | 64 |
| Learning rate | 0.001 |
| Diffusion steps | 300 |
| Final training noise MSE | 0.0713 |
| Final validation noise MSE | 0.0725 |
| Lowest validation noise MSE | 0.0709 at epoch 25 |
| Mean CLIP cosine similarity | 0.284233 across five samples |

The generation cell loads the best validation checkpoint. I used the loss curve and generated images together to assess the run. CLIP measures similarity between image and text representations. Its score is not an accuracy percentage.
