In the context of representation learning and natural language processing, the geometry of the embedding space greatly impacts the performance of models on downstream tasks, particularly those relying on [[Cosine-Similarity]] or [[Euclidean distance|Machine-Learning-&-Data-Science-Distance-Metrics-Euclidean-Distance-vs-Cosine-Similarity]]. Embeddings generally fall into two geometric distributions: **anisotropic** and **isotropic**.

## Anisotropic Embeddings

**Anisotropy** refers to a geometric property where embedding vectors are not uniformly distributed in the vector space but instead cluster in a narrow cone or specific directions. 

When embeddings are highly anisotropic:
- Random pairs of words or sentences have an unusually high [[Cosine-Similarity]] (often $> 0.8$ ), even if they are semantically unrelated.
- The vector space has "dead zones" with no representations.
- A few singular values dominate the embedding matrix.

### The Representation Degeneration Problem
State-of-the-art Large Language Models (LLMs) like BERT, RoBERTa, and GPT families often produce highly anisotropic representations. This phenomenon is termed the **Representation Degeneration Problem**. It is theorised to occur because:
1. **[[Machine-Learning-&-Data-Science-Large-Language-Models-Exposure-Bias]] and Frequency Effects**: High-frequency words push the representations in specific directions, overwhelming the semantic nuances of low-frequency words.
2. **Softmax Bottleneck**: The standard language modelling objective pushes the model to distinguish correct tokens from a large vocabulary, inadvertently causing representations to cluster into constrained sub-spaces to easily separate the target from the vast number of negative samples.

## Isotropic Embeddings

**Isotropy** is the opposite property. In an **isotropic** embedding space, vectors are uniformly distributed across all directions of the hypersphere. 

Desirable properties of an isotropic space:
- Inner products and cosine similarities more accurately reflect true semantic similarity.
- The representation capacity of the vector space is fully utilised.

## Whitening (Transformation to Isotropy)

**Whitening** is a common post-processing technique used to mitigate anisotropy and convert an anisotropic embedding space into an isotropic one. It aims to transform the embedding distribution such that its covariance matrix becomes the identity matrix $I$.

Given a set of intermediate or final sentence embeddings $H \in \mathbb{R}^{N \times D}$ (where $N$ is the number of samples and $D$ is the embedding dimension):

1. **Centering**: Subtract the mean vector $\mu$ from all embeddings to centre the distribution around the origin.
   $$ x_i = h_i - \mu $$

2. **Covariance Matrix**: Compute the covariance matrix $\Sigma$ of the centred embeddings.
   $$ \Sigma = \frac{1}{N} \sum_{i=1}^N x_i x_i^T $$

3. **Transformation Matrix**: Find a matrix $W$ such that $W^T \Sigma W = I$. This is typically done using Principal Component Analysis (PCA) via Singular Value Decomposition (SVD), or Cholesky decomposition.
   Using SVD: $\Sigma = U \Lambda U^T$
   The whitening matrix is computed as $W = U \Lambda^{-1/2}$

4. **Apply Whitening**:
   $$ \tilde{h}_i = W^T (h_i - \mu) $$

These whitened embeddings $\tilde{h}_i$ will now have a zero mean and an identity covariance matrix, naturally spreading them out across the vector space. This simple linear transformation often yields massive improvements in semantic textual similarity (STS) benchmarks without requiring fine-tuning of the underlying model.

### Related Post-Processing Techniques
Alongside whitening, other techniques to encourage isotropy include:
- **Flow-based models**: Using normalising flows to map embeddings to a standard Gaussian distribution.
- **Contrastive Learning**: Frameworks like SimCSE explicitly push negative pairs apart during fine-tuning, which naturally enforces a more isotropic space.
