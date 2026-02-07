Group Query Attention (GQA) and Multi Query Attention (MQA) are variants of the standard [[Machine-Learning-&-Data-Science-Architecture-Transformer-Attention]] mechanism designed to reduce the memory bandwidth requirements of loading keys and values during inference.
## Multi-Head Attention (MHA)
In standard Multi-Head Attention (used in the original [[Machine-Learning-&-Data-Science-Architecture-Transformer-Transformer]]), there are $H$ query heads, $H$ key heads, and $H$ value heads. Each head has its own unique set of learned projections.
*   **Ratio**: 1 Query Head : 1 Key Head : 1 Value Head.
*   **Drawback**: During auto-regressive generation, loading the large KV cache for every step consumes significant memory bandwidth, often becoming the bottleneck rather than compute.
## Multi Query Attention (MQA)
Multi Query Attention takes the optimisation to the extreme. It uses multiple query heads but shares a **single** key head and a **single** value head across all query heads.
*   **Ratio**: $H$ Query Heads : 1 Key Head : 1 Value Head.
*   **Benefit**: Drastically reduces the size of the KV cache (by a factor of $H$ ) and the memory bandwidth required to load it.
*   **Drawback**: Can lead to quality degradation and training instability compared to MHA.
## Group Query Attention (GQA)
Group Query Attention is a middle-ground approach that interpolates between MHA and MQA. It divides the query heads into $G$ groups, and each group shares a single key head and value head.
*   **Ratio**: $H$ Query Heads : $G$ Key/Value Heads (where $1 < G < H$ ).
*   **Benefit**: GQA achieves a quality close to MHA while providing speed and memory efficiency comparable to MQA.
*   **Adoption**: This method has become the standard for many modern Large Language Models (e.g., Llama 2, Llama 3) to support long contexts and efficient inference.

![](images/Pasted%20image%2020251213154658.png)

### Summary Table

| Mechanism | Query Heads | Key/Value Heads | KV Cache Size              | Quality |
| :-------- | :---------- | :-------------- | :------------------------- | :------ |
| **MHA**   | $H$         | $H$             | Large                      | Best    |
| **GQA**   | $H$         | $G$             | Moderate ( $H/G$ reduction) | Good    |
| **MQA**   | $H$         | 1               | Small ( $H$ reduction)      | Lower   |
