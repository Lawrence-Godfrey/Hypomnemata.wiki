Variational Autoencoders (VAEs) are a class of generative models introduced by Kingma and Welling in 2013. Unlike standard autoencoders, which map inputs to a fixed vector in the latent space, VAEs map inputs to a probability distribution. This allows them to generate new, synthetic data by sampling from this learned distribution.
## Architecture
A VAE consists of three primary components:
1. **Probabilistic Encoder (Recognition Model)**: Instead of outputting a single latent vector $z$ , the encoder outputs the parameters of a probability distribution (typically a Gaussian). For an input $x$ , it produces a mean vector $\mu$ and a variance vector $\sigma^2$.
2. **Latent Space**: A continuous space where similar data points are grouped together. To get a specific latent representation $z$ , we sample from the distribution defined by $\mu$ and $\sigma^2$ : $z \sim \mathcal{N}(\mu, \sigma^2)$.
3. **Probabilistic Decoder (Generative Model)**: The decoder takes the sampled latent vector $z$ and reconstructs the original input, outputting the parameters of the distribution of the data $p(x|z)$.
## The Reparameterisation Trick
A major challenge in training VAEs is that the sampling operation $z \sim \mathcal{N}(\mu, \sigma^2)$ is non-differentiable, which prevents backpropagation from flowing through the latent layer to the encoder.

The **reparameterisation trick** solves this by expressing the random variable $z$ as a deterministic function of $\mu$ , $\sigma$ , and an independent noise variable $\epsilon$ sampled from a standard normal distribution $\mathcal{N}(0, 1)$ :
$$ z = \mu + \sigma \odot \epsilon $$
Because $\epsilon$ handles the stochasticity, the gradients can now flow deterministically through $\mu$ and $\sigma$ back to the encoder.
## Loss Function: The ELBO
VAEs are trained to maximise the Evidence Lower Bound (ELBO), which is equivalent to minimising the following loss function:

$$ L = L_{\text{reconstruction}} + L_{\text{regularisation}} $$
$$ L = -\mathbb{E}_{q(z|x)}[\log p(x|z)] + D_{\text{KL}}(q(z|x) || p(z)) $$

1. **Reconstruction Loss** ( $-\mathbb{E}_{q(z|x)}[\log p(x|z)]$ ): Measures how well the decoder can reconstruct the input $x$ from the sampled latent vector $z$. This is often implemented as Mean Squared Error (for continuous data) or Binary Cross-Entropy (for binary data).
2. **KL Divergence** ( $D_{\text{KL}}$ ): Acts as a regulariser. It measures the difference between the learned latent distribution $q(z|x)$ and a prior distribution $p(z)$ (usually a standard normal distribution $\mathcal{N}(0, 1)$ ). This forces the latent space to be continuous and well-structured, preventing the model from simply memorising the training data.
## Limitations and Extensions
While VAEs are mathematically elegant and provide a structured latent space, they often produce blurry images compared to Generative Adversarial Networks (GANs). This is partly due to the continuous nature of the latent space and the reconstruction loss.

To address some of these limitations, extensions like [[Machine-Learning-&-Data-Science-Architecture-Vector-Quantised-Variational-Autoencoders]] (VQ-VAEs) were developed, which use a discrete latent space to avoid issues like posterior collapse and to better model discrete data.
