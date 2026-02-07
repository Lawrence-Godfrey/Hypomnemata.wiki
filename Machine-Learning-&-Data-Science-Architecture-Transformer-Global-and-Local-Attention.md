Global and local attention layers are architectural modifications to the standard [[Machine-Learning-&-Data-Science-Architecture-Transformer-Transformer]] self-attention mechanism, designed to improve efficiency (particularly for inference and KV caching) while maintaining the model's ability to capture long-range dependencies.
## Local (Sliding Window) Attention
In standard global attention, every token attends to every other token in the sequence, resulting in $O(N^2)$ complexity. Local attention restricts the receptive field of each token to a "sliding window" of neighbouring tokens (e.g., the previous $W$ tokens).

This reduces the computational complexity to $O(N \times W)$. Crucially for inference, it limits the size of the Key-Value (KV) cache. Once a token falls out of the sliding window, its keys and values can be discarded from the cache, bounding the memory requirement regardless of sequence length.
## Global Attention
While local attention is efficient, it prevents tokens from attending to information outside their window, potentially losing global context. To address this, "Global" attention layers are interspersed with local layers. In a global layer, tokens attend to the entire sequence history.

![](images/Pasted%20image%2020251213154534.png)
## Interleaving for Efficient KV Caching
By interleaving local and global attention layers, models can achieve a balance between efficiency and performance.

For example, a pattern might look like:
`Local -> Local -> Global -> Local -> Local -> Global ...`

This strategy is notably employed in **Gemma 2** and **Gemma 3**. In these models, the majority of layers are local (sliding window), with global attention layers inserted periodically (e.g., every other layer or every few layers).
### Benefits for KV Caching
The primary advantage of this hybrid approach is the massive reduction in KV cache size.
*   **Local Layers**: Only need to store the last $W$ tokens in the KV cache.
*   **Global Layers**: Must store the full history, but since they appear less frequently (e.g., only 50% or 25% of layers), the total memory footprint is significantly reduced compared to a standard Transformer where every layer caches the full history.

This allows for much larger batch sizes or longer context lengths during inference on memory-constrained hardware.
