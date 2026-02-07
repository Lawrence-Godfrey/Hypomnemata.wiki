Gradient Accumulation is a technique used during training to effectively increase the batch size without requiring more GPU memory. It works by accumulating [[gradients|Machine-Learning-&-Data-Science-Supervised-Learning-Gradient-Descent]] over multiple mini-batches before performing a weight update. 

This can lead to more stable training and better convergence, especially when the optimal batch size exceeds the memory capacity of the hardware.
## How it Works
1.  **Forward Pass**: For each mini-batch, perform the forward pass and compute the loss.
2.  **Backward Pass**: Compute the gradients with respect to the loss, but instead of updating the model weights immediately, accumulate these gradients in memory.
3.  **Weight Update**: After a predefined number of mini-batches (the accumulation steps), perform a single weight update using the accumulated gradients, and then reset the gradient accumulators.
## Notes
- You have to scale the loss by the number of accumulation steps to ensure that the magnitude of the gradients remains consistent with what it would be if you were using a larger batch size.
- Accumulating gradients can lead to longer training times per epoch.
- Accumulating gradients can increase memory pressure.
- In distributed training, this can reduce the communication overhead since updates are less frequent.
