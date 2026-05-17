Teacher forcing is a training technique used for autoregressive sequence generation models, such as [[Machine-Learning-&-Data-Science-Architecture-Recurrent-Neural-Networks]] and [[Machine-Learning-&-Data-Science-Architecture-Transformer-Transformer]] architectures. It involves using the ground truth from a prior time step as input for the current time step, rather than using the model's own generated output.

The term "teacher forcing" comes from the idea that the model is being guided by a "teacher" (the ground truth data) that forces it to stay on the correct path during training, even if it makes a mistake.

![](images/Pasted%20image%2020260307170542.png)
### Mechanism
In a standard autoregressive model, the prediction at time step $t$ depends on the predictions made at previous time steps. Without teacher forcing, the model would generate a token at $t-1$ , and this generated token would be fed back into the model to predict the token at $t$.

With teacher forcing, the model is instead fed the actual, correct token from the training sequence at $t-1$ to predict the token at $t$. This is done regardless of what the model actually predicted at $t-1$.
### Advantages
- **Faster Convergence**: By providing the correct context at each step, the model learns the conditional distributions much faster. It doesn't have to spend time recovering from its own early mistakes, which can derail the entire sequence generation process early in training.
- **Stability**: It prevents compounding errors during training, making the optimisation process more stable and predictable.
### Disadvantages
The primary drawback of teacher forcing is that it creates a mismatch between the training and inference phases. During inference, the ground truth is not available, and the model must rely on its own previous predictions. This discrepancy leads to a problem known as [[Machine-Learning-&-Data-Science-Large-Language-Models-Exposure-Bias]], where the model struggles to recover from its own mistakes because it was never exposed to them during training.