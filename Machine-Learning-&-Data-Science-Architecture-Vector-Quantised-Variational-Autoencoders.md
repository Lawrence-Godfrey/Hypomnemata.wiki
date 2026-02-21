Vector Quantised Variational Autoencoders (VQ-VAEs) are a type of generative model that learn discrete latent representations, unlike standard [[Machine-Learning-&-Data-Science-Architecture-Variational-Autoencoders]] (VAEs) which learn continuous representations. They were introduced by van den Oord et al. in the 2017 paper "Neural Discrete Representation Learning".

By learning discrete representations, VQ-VAEs avoid the "posterior collapse" issue often seen in standard VAEs and can naturally model data that is inherently discrete, such as language, speech, and certain aspects of images.
## Architecture
The VQ-VAE architecture consists of three main components:
1. **Encoder**: A neural network that maps the input data $x$ to a continuous latent representation $z_e(x)$.
2. **Vector Quantisation (VQ) Layer / Codebook**: A dictionary of $K$ learnable embedding vectors $e_i \in \mathbb{R}^D$ , where $i \in \{1, 2, \dots, K\}$. The continuous output of the encoder $z_e(x)$ is mapped to the nearest vector in this codebook.
3. **Decoder**: A neural network that takes the discrete latent representation $z_q(x)$ and reconstructs the original input data $\hat{x}$.
### The Quantisation Process
The core innovation of the VQ-VAE is the quantisation step. Given the encoder output $z_e(x)$ , the VQ layer finds the nearest embedding vector $e_k$ in the codebook using Euclidean distance:

$$ z_q(x) = e_k \quad \text{where} \quad k = \text{argmin}_j ||z_e(x) - e_j||_2 $$

This discrete vector $z_q(x)$ is then passed to the decoder.
## Training and Loss Function
Training a VQ-VAE presents a challenge: the $\text{argmin}$ operation used in the quantisation step is non-differentiable, meaning standard backpropagation cannot flow from the decoder to the encoder.
### Straight-Through Estimator (STE)
To solve this, VQ-VAEs use the **Straight-Through Estimator**. During the forward pass, the discrete vector $z_q(x)$ is passed to the decoder. During the backward pass, the gradients from the decoder are copied directly to the encoder output $z_e(x)$ , effectively bypassing the non-differentiable quantisation step.
### The Loss Function
The total loss function for a VQ-VAE consists of three terms:

$$ L = L_{\text{reconstruction}} + L_{\text{codebook}} + \beta L_{\text{commitment}} $$

$$ L = -\log p(x|z_q(x)) + ||\text{sg}[z_e(x)] - e||_2^2 + \beta ||z_e(x) - \text{sg}[e]||_2^2 $$

1. **Reconstruction Loss** ( $-\log p(x|z_q(x))$ ): Measures how well the decoder reconstructs the input $x$ from the discrete representation $z_q(x)$. This optimises both the encoder and decoder.
2. **Codebook Loss** ( $||\text{sg}[z_e(x)] - e||_2^2$ ): Updates the codebook vectors to move closer to the encoder outputs. The $\text{sg}[\cdot]$ is the **stop-gradient** operator, which prevents gradients from flowing into its argument. This term only updates the codebook embeddings $e$.
3. **Commitment Loss** ( $\beta ||z_e(x) - \text{sg}[e]||_2^2$ ): Encourages the encoder output to commit to a codebook vector and prevents it from fluctuating too much between different codebook vectors. This term only updates the encoder weights. $\beta$ is a hyperparameter that controls the strength of this commitment (often set to 0.25).
## Applications and Extensions
VQ-VAEs have been highly successful in various domains:
- **Image Generation**: Models like VQGAN (Vector Quantised Generative Adversarial Network) combine VQ-VAEs with adversarial training to generate high-fidelity images. The discrete tokens can then be modelled autoregressively using [[Machine-Learning-&-Data-Science-Architecture-Transformer-Transformer]]s (as seen in the original DALL-E).
- **Audio Generation**: Used in models like OpenAI's Jukebox to compress raw audio into discrete codes, which are then modelled with autoregressive [[Machine-Learning-&-Data-Science-Architecture-Transformer-Transformer]]s.
- **Video Generation**: Extending the codebook to spatial-temporal dimensions allows for efficient video compression and generation.
