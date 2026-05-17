Greedy decoding is one of the simplest deterministic token generation strategies. At each decoding step, the model stringently selects the single token with the highest predicted probability.

Mathematically, the selected token $w_t$ at time step $t$ is:

$$ w_t = \arg\max P(w | w_1 \ldots w_{t-1}) $$

While computationally fast and straightforward to implement, greedy decoding often leads to sub-optimal entire sequences because it lacks look-ahead functionality. This shortsightedness frequently causes the model to suffer from repetitive text generation and limits the diversity that might be introduced by stochastic methods like [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Nucleus-Sampling]] or more sophisticated searches like [[Machine-Learning-&-Data-Science-Architecture-Transformer-Sampling-Beam-Search]].