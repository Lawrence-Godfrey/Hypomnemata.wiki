RMSNorm (Root Mean Square Layer Normalisation) is a normalisation technique used in deep neural networks, particularly in modern [[Machine-Learning-&-Data-Science-Architecture-Transformer-Transformer]] architectures like Llama and Gopher. It is a simplification of the standard Layer Normalisation (LayerNorm).
## Mechanism
Standard LayerNorm normalises the input by subtracting the mean and dividing by the standard deviation. RMSNorm simplifies this by assuming the mean is zero and only scaling the activations by the root mean square (RMS).

Given an input vector $a$ , the RMS is calculated as:
$$ \text{RMS}(a) = \sqrt{\frac{1}{n} \sum_{i=1}^{n} a_i^2} $$

The normalised output $\bar{a}_i$ is then:
$$ \bar{a}_i = \frac{a_i}{\text{RMS}(a)} \cdot g_i $$
where $g_i$ is a learnable gain parameter.
## Scaling by $\sqrt{d}$
You might notice that dividing by the RMS involves a factor of $\frac{1}{\sqrt{n}}$ (or $\frac{1}{\sqrt{d}}$ where $d$ is the dimension scale):
$$ \frac{a}{\text{RMS}(a)} = \frac{a}{\frac{1}{\sqrt{n}} ||a||_2} = \sqrt{n} \cdot \frac{a}{||a||_2} $$

This means that RMSNorm effectively projects the input vector onto a **hypersphere of radius $\sqrt{n}$**.

![](images/Pasted%20image%2020251213153812.png)
## Improvements over LayerNorm

1.  **Computational Efficiency**: By removing the calculation of the mean and the subtraction step, RMSNorm reduces the computational overhead. While the theoretical complexity is the same, the reduction in operations leads to faster execution in practice.
2.  **Simplicity**: It enforces the intuition that the magnitude of the activations is more important for normalisation than the shift (mean).
3.  **Stability**: It has been shown to provide comparable or better training stability and convergence speed for large language models compared to standard LayerNorm.

RMSNorm is often applied as **Pre-Norm** (before the attention and feed-forward blocks) in modern LLMs.
