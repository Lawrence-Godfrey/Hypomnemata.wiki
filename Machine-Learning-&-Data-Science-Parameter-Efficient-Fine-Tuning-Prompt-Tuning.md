Prompt Tuning is a **Parameter-Efficient Fine-Tuning (PEFT)** technique introduced in "The Power of Scale for Parameter-Efficient Prompt Tuning" (Lester et al., 2021). It adapts frozen pre-trained language models to downstream tasks by learning a small set of trainable "soft prompt" vectors that are prepended to the input text embeddings.

Unlike **[[Machine-Learning-&-Data-Science-Parameter-Efficient-Fine-Tuning-Prefix-Finetuning]]**, which adds learnable parameters to every layer of the Transformer, Prompt Tuning only adds parameters to the **input embedding layer**.
## How it Works
1.  **Freeze Model Weights**: The entire pre-trained Large Language Model (LLM) is frozen.
2.  **Add Soft Prompts**: A sequence of trainable continuous vectors (soft prompts) is prepended to the input embeddings.
3.  **Task-Specific Optimisation**: During training, only these soft prompt vectors are updated via backpropagation, while the rest of the model remains unchanged.

This creates a task-specific "context" that guides the model's generation.
![](images/Pasted%20image%2020260207124810.png)
## Key Properties
-   **Simplicity**: It is simpler than other PEFT methods like [[Machine-Learning-&-Data-Science-Parameter-Efficient-Fine-Tuning-Prefix-Finetuning]] or Adapter layers.
-   **Scale Dependency**: Research shows that Prompt Tuning becomes competitive with full fine-tuning as the model size increases (hence "The Power of Scale"). For smaller models, it may underperform compared to [[Machine-Learning-&-Data-Science-Parameter-Efficient-Fine-Tuning-Prefix-Finetuning]].
-   **Task Switching**: Switching tasks simply involves swapping the small soft prompt matrix, making it highly efficient for multi-task serving.
## Comparison to Other Methods

| Method                    | Parameters Tuned | Modifies                            |
| :------------------------ | :--------------- | :---------------------------------- |
| **Full Fine-Tuning**      | 100%             | All weights                         |
| **[[Machine-Learning-&-Data-Science-Parameter-Efficient-Fine-Tuning-Prefix-Finetuning]]** | ~0.1% - 3%       | Every layer's attention keys/values |
| **Prompt Tuning**         | < 0.1%           | Input embeddings only               |
## Advantages
 - **Built in regularisation**: It's very difficult to have forgetting with prompt tuning because of their limited capacity and direct affect on weights. 
 - **Hot-swappable**: Because the finetuned vectors can simple be prepended to the input, you can very easily train different soft prompts on different tasks or domains and swap between them on request, making for very efficient finetuning, similar to [[Research-Paper-Explanations-Parameter-Efficient-Fine-Tuning-2021---LoRA]].
## Limitations
-  **Hard vs. Soft Prompts**: Unlike discrete text prompts (hard prompts) engineered by humans, soft prompts are continuous vectors and are not interpretable as natural language.
-  **Convergence**: It can take longer to train than full fine-tuning.
-  **Capacity**: Of course, limited capacity to learn.