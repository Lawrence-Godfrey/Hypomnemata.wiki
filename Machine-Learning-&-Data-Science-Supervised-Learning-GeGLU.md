GeGLU (Gated [[GELU|Machine-Learning-&-Data-Science-Supervised-Learning-GELU-Activation]]) is an activation function used in the feed-forward networks (FFN) of modern [[Machine-Learning-&-Data-Science-Architecture-Transformer-Transformer]] models. It is a variant of the Gated Linear Unit (GLU) that utilizes the [[Machine-Learning-&-Data-Science-Supervised-Learning-GELU-Activation]] function.
## Definition
The GeGLU activation function is defined as the component-wise product of two linear projections of the input, one of which is passed through a GELU activation.

Given an input $x$ and weights $W, V$ (and optional biases $b, c$ ):
$$ \text{GeGLU}(x, W, V) = \text{GELU}(xW + b) \odot (xV + c) $$

Here, $\odot$ denotes element-wise multiplication. The input $x$ is projected into two separate vectors. One vector acts as a "gate" (controlled by the GELU function) that modulates the other vector.
## Improvements over Previous Approaches
1.  **Gating Mechanism**: Unlike standard activation functions like [[Machine-Learning-&-Data-Science-Supervised-Learning-ReLU]] or [[GELU|Machine-Learning-&-Data-Science-Supervised-Learning-GELU-Activation]] which operate on a single projection ( $f(xW)$ ), GeGLU involves a multiplicative interaction between two linear projections. This gating mechanism allows the network to select which information to pass through more effectively.
2.  **Performance**: Empirical studies (e.g., by Shazeer et al., 2020) have shown that GLU variants, and specifically GeGLU, consistently outperform standard ReLU or GELU activations in Transformer models, leading to lower perplexity and better convergence.
3.  **Adoption**: Due to these benefits, GeGLU has been adopted in major large language models such as PaLM and Llama 2/3 (often in a SwiGLU variant, which uses Swish instead of GELU, but the principle is identical).
## Computational Cost
GeGLU requires two matrix multiplications (for $W$ and $V$ ) instead of one for the hidden layer of the FFN. To maintain the same parameter count and computational budget as a standard FFN, the hidden dimension size is typically reduced (often by a factor of $2/3$ ).
