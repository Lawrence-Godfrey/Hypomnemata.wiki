Temperature scaling or sampling modifies the probability distribution over the vocabulary before a token is sampled. It involves dividing the raw logits by a temperature parameter $T$ before applying the softmax function to derive probabilities.

![](images/Pasted%20image%2020260307180711.png)

Given logits $z_i$ , the new probabilities are calculated as:

$$ P(w_i) = \frac{\exp(z_i / T)}{\sum_j \exp(z_j / T)} $$

- $T = 1$ : The model employs standard softmax.
- $T < 1$ : Reduces the entropy of the distribution, making it sharper. This increases the model's confidence in the most likely tokens, making the text less creative but more conservative and deterministic.
- $T > 1$ : Flattens the distribution, increasing the likelihood of selecting lower-probability tokens. This encourages diversity and more creative text generation but increases the risk of incoherence.

Temperature scaling is typically combined with other truncation methods such as [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Nucleus-Sampling]] or [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Top-k-Sampling]].