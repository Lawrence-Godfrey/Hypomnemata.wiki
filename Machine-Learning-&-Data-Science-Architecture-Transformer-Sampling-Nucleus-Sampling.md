Nucleus sampling, also referred to as Top-$p$ sampling or Nuclear Sampling, is a stochastic decoding strategy used in language models to select the next token during text generation.
Unlike [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Top-k-Sampling]], which statically considers a fixed number of the most likely tokens, nucleus sampling dynamically chooses from the smallest possible set of tokens whose cumulative probability exceeds the probability $p$.

![](images/Pasted%20image%2020260307175815.png)

The set of tokens $V^{(p)}$ is chosen such that:

$$ \sum_{w \in V^{(p)}} P(w | \text{context}) \ge p $$

Once this subset is identified, the probabilities of the tokens within the nucleus are re-scaled so that they sum to 1 before sampling.

Often used alongside [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Temperature-Sampling]], this approach successfully adapts to the shape of the probability distribution. It avoids truncating the long tail unnecessarily when the model is uncertain and avoids keeping sub-optimal options when the model is highly confident about the next few tokens.