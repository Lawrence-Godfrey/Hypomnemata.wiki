**KV Caching** (Key-Value Caching) is an optimisation technique used during the inference phase of autoregressive **Transformer** models to speed up token generation. It works by storing the **Key (K)** and **Value (V)** matrices of previously processed tokens so they don't need to be recomputed at every step.
## The Problem: Redundant Computation
In autoregressive generation, the model predicts the next token based on the sequence of all previous tokens.
1.  **Step 1**: The model processes the input "Machine learning" to predict "is".
2.  **Step 2**: The model processes "Machine learning is" to predict "fun".

Without caching, to generate the token at step $t$ , the model would have to process all tokens from $0$ to $t-1$ again to compute their attention representations. This results in $O(N^2)$ computational complexity for generating a sequence of length $N$ , which is extremely inefficient.

![](images/Pasted%20image%2020260207125921.png)
## The Solution: Caching Keys and Values
In the self-attention mechanism:
$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

For a new token $x_t$ , the model computes a query $q_t$ , a key $k_t$ , and a value $v_t$. To compute the attention scores, $q_t$ needs to attend to all previous keys $K_{<t}$ and values $V_{<t}$.

Critically, the vector representations (keys and values) of previous tokens **do not change** as new tokens are generated (in standard causal attention). Therefore:
1.  We compute $k_t$ and $v_t$ for the *current* token only.
2.  We append them to a cache containing all previous $[K_{0}, ..., K_{t-1}]$ and $[V_{0}, ..., V_{t-1}]$.
3.  We compute attention using $q_t$ against this grown cache.

This reduces the complexity of generating a single token from $O(t)$ (recomputing history) to $O(1)$ (constant compute per step, though memory access grows), making the total generation linear $O(N)$.
## Memory Implications
While KV caching saves computation (FLOPs), it trades it for **memory (VRAM)**. The cache size grows linearly with:
-   Sequence length (Context window)
-   Batch size
-   Model dimensions (hidden size, number of layers, number of heads)
$$ \text{Cache Size} = 2 \times \text{Batch} \times \text{Length} \times \text{Layers} \times \text{Heads} \times \text{Head Dim} \times \text{Precision} $$
For long-context models, the KV cache can become huge, often exceeding the memory required for the model weights themselves.
## Variants and Optimisations
Because the KV cache is a memory bottleneck, several architectural innovations aim to reduce its size:
-   **Multi-Query Attention (MQA)**: Using a single Key and Value head shared across all Query heads. Drastically reduces cache size (e.g., by factor of number of heads).
-   **Grouped-Query Attention (GQA)**: A middle ground between standard Multi-Head Attention (MHA) and MQA. Groups query heads to share a smaller number of KV heads (e.g., used in Llama-2-70b).
-   **PagedAttention**: Efficient memory management technique (popularized by vLLM) that stores KV blocks in non-contiguous memory, similar to OS virtual memory paging, to reduce fragmentation and waste.
