Beam search is a heuristic search algorithm that explores a sequence of text by maintaining multiple active candidate paths (the "beam width" $B$ ) at each generation step.

Instead of making a singular greedy choice like [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Greedy-Decoding]], beam search considers sequences that yield the highest cumulative probability over time. While it explores multiple paths, it completely avoids exponential explosion by rigorously pruning the search tree. 

![](images/Pasted%20image%2020260307172826.png)

### Why it doesn't grow exponentially
A common misconception is that a beam width of $B=2$ means starting with 2 tokens, branching them into 4 sequence candidates, then 8, 16, etc. This would result in billions of forward passes very quickly. 

Instead, beam search maintains *exactly* $B$ active sequences at each generation step. 
For a beam width of $B=2$ :
1. **Step 1:** The model outputs the top 2 most probable tokens. (2 active sequences)
2. **Step 2:** For *both* of those 2 sequences, the model predicts the next possible tokens. From all the combined probabilities of Sequence 1 + its next tokens and Sequence 2 + its next tokens, the algorithm selects the **top 2 most probable sequences overall**. (Still only 2 active sequences)
3. **Step 3:** The process repeats, always pruning down to only the top $B$ paths.

Although more computationally demanding than greedy decoding (requiring $B$ times as many forward passes per token), it scales linearly with the sequence length rather than exponentially, making it a highly practical approach for tasks prioritizing precision, such as machine translation or code generation.

However, for tasks that demand creative or varied outputs like conversational AI, stochastic methods such as [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Nucleus-Sampling]] are often favoured because beam search can result in overly generic or repetitive output loops.