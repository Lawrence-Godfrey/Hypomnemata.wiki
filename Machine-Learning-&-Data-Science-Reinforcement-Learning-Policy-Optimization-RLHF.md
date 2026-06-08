Reinforcement Learning from Human Feedback (RLHF) is a training framework for aligning a model's behaviour with human judgements. Instead of specifying a hand-written reward function, humans provide demonstrations, rankings, or preference comparisons, and the system learns a reward signal from that feedback.

RLHF was popularised by OpenAI's [InstructGPT paper](https://arxiv.org/abs/2203.02155), where they showed how SFT followed by RLHF produced more "aligned" language models, but RLHF was already used for alignment before the LLM era. 

In language model training, RLHF is usually used after large-scale pretraining. A pretrained model already knows language patterns, facts, and broad capabilities, but it may not reliably follow instructions, refuse unsafe requests, or produce responses that humans prefer. RLHF turns these qualitative preferences into an optimisation signal.
## Why RLHF is Needed
For many tasks, the true objective is difficult to write down as a simple loss function. We may want a model to be helpful, truthful, harmless, concise, calibrated, and context-aware, but each of these is underspecified.
Standard supervised learning can train on high-quality demonstrations, but it only teaches the model to imitate examples. It does not directly optimise for comparative human preference, especially when many outputs are plausible but some are more useful than others.
RLHF addresses this by learning a reward model from human comparisons, then using [[Machine-Learning-&-Data-Science-Reinforcement-Learning-Policy-Optimization-Policy-Gradient-Optimisation]] methods such as [[Machine-Learning-&-Data-Science-Reinforcement-Learning-Policy-Optimization-PPO]] to improve the policy against that learned reward.
## Standard RLHF Pipeline
The classic RLHF pipeline has three stages.
### 1. Supervised Fine-Tuning
Start with a pretrained language model and fine-tune it on human-written demonstrations. This stage is often called supervised fine-tuning (SFT) or instruction tuning.
The model is trained with the usual next-token prediction objective, often using [[Machine-Learning-&-Data-Science-Supervised-Learning-Teacher-Forcing]]. If $y$ is a target response to prompt $x$ , the objective is:
$$
\max_\theta \sum_t \log \pi_\theta(y_t | x, y_{<t})
$$
SFT gives the policy a reasonable starting point before reinforcement learning begins. Without it, the policy may explore too many low-quality outputs, making human preference learning and reward optimisation unstable.
### 2. Reward Model Training
Next, humans compare model outputs. For a prompt $x$ , the model may generate two responses $y_w$ and $y_l$ , where $y_w$ is preferred over $y_l$.
A reward model $r_\phi(x, y)$ is trained to assign higher scores to preferred responses. A common objective is the Bradley-Terry preference loss:
$$
\mathcal{L}_{RM}(\phi) = -\mathbb{E}_{(x, y_w, y_l)} \left[\log \sigma(r_\phi(x, y_w) - r_\phi(x, y_l))\right]
$$
This objective says: make the reward of the winning response larger than the reward of the losing response.
The reward model is not a perfect representation of human values. It is a learned proxy, trained on limited and noisy comparisons. This proxy nature is the source of many RLHF failure modes.
In the original RLHF paper annotators rank a number of model outputs for a given prompt, and this loss is averaged over all K choose N pairs of comparisons, producing a more sample-efficient learning signal. 
### 3. Policy Optimisation
Finally, the SFT model is treated as the initial policy, and reinforcement learning is used to maximise the learned reward.
For a response $y$ sampled from the current policy $\pi_\theta$ , the high-level objective is:
$$
\max_\theta \mathbb{E}_{y \sim \pi_\theta(\cdot|x)}[r_\phi(x, y)]
$$
In practice, this is usually regularised with a KL penalty that keeps the policy close to a reference model $\pi_{ref}$ , often the SFT model:
$$
\max_\theta \mathbb{E}_{y \sim \pi_\theta(\cdot|x)}\left[r_\phi(x, y) - \beta D_{KL}(\pi_\theta(\cdot|x) || \pi_{ref}(\cdot|x))\right]
$$
The KL term prevents the policy from moving too far away from the fluent and capable supervised model. Without it, the policy may exploit weaknesses in the reward model and produce unnatural text that receives high reward.
## Policy Gradient View
If the reward is assigned to a whole generated response, RLHF can be understood through the policy gradient estimator:
$$
\nabla_{\theta}J(\theta) \simeq \frac{1}{N}\sum_{i=1}^{N}\left(\sum_{t=0}^{T} \nabla_{\theta} \log \pi_{\theta}(a_{i,t} | s_{i,t})\right)\left(\sum_{t'=t}^{T}r(s_{i,t'},a_{i,t'})\right)
$$
This says that actions which lead to high future reward should become more likely, while actions leading to low reward should become less likely.
For language models, the actions are tokens. The optimisation nudges the model to increase the probability of token sequences that receive high human-derived reward. This is the same core idea as [[Machine-Learning-&-Data-Science-Reinforcement-Learning-Policy-Optimization-REINFORCE]], but modern RLHF systems usually use lower-variance actor-critic style methods with [[advantage estimation|Advantage-Estimation/Overview]].
## PPO in RLHF
[[Machine-Learning-&-Data-Science-Reinforcement-Learning-Policy-Optimization-PPO]] became the standard RLHF algorithm because it provides a practical compromise between stability and implementation complexity.
PPO uses the importance sampling ratio:
$$
r_t(\theta) = \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)}
$$
and clips this ratio so that a single update cannot change the policy too aggressively:
$$
L^{CLIP}(\theta) = \mathbb{E}_t \left[ \min(r_t(\theta) A_t, \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon) A_t) \right]
$$
In RLHF, $A_t$ estimates whether a token or response was better than expected according to the reward model and critic. In the original RLHF paper, the advantage was estimated using a value function which was initialised from the reward model and trained along side the policy. The clipping mechanism limits destructive policy updates, while the KL penalty keeps the model close to the reference policy.
## Reward Modelling and Reward Hacking
The reward model is only an approximation of human preference. During policy optimisation, the model may learn to exploit systematic errors in that approximation. This is known as reward hacking or reward model over-optimisation.
Examples include:
- Producing verbose answers because the reward model associates length with helpfulness.
- Using confident language even when the answer is uncertain.
- Satisfying superficial formatting preferences while ignoring the real task.
- Finding strange completions that score highly under the reward model but look bad to humans.
This is closely related to the broader reward specification problem discussed in [[Machine-Learning-&-Data-Science-Reinforcement-Learning-Fundamentals-Challenges-in-RL]]. The more optimisation pressure is applied to an imperfect reward model, the more likely the policy is to exploit its blind spots. The clipping and KL penalty mechanisms in PPO-style RLHF mitigate this to an extent.
## RLHF, RLAIF, and Direct Preference Optimisation
RLHF specifically uses human feedback. Related methods change where the preference signal comes from or how it is optimised.
**RLAIF** uses AI-generated feedback instead of, or in addition to, human labels. This can reduce annotation cost but inherits biases and blind spots from the evaluator model.
**[[Direct Preference Optimisation (DPO)|DPO]]** skips explicit reward modelling and reinforcement learning. It optimises the policy directly from preference pairs by treating the preference data as an implicit reward signal. DPO is simpler and more stable than PPO-style RLHF, but it has different tradeoffs in exploration and online optimisation.
**Constitutional AI** uses written principles to guide feedback and revision. It can be seen as a way to structure the preference signal around explicit rules rather than relying only on pairwise human comparisons.
## Strengths
- Allows optimisation for subjective qualities that are hard to encode as supervised labels.
- Uses human comparisons, which are often easier to provide than perfect demonstrations.
- Can make pretrained language models more instruction-following, helpful, and aligned with user expectations.
- Fits naturally with policy optimisation algorithms such as [[Machine-Learning-&-Data-Science-Reinforcement-Learning-Policy-Optimization-PPO]] and [[Machine-Learning-&-Data-Science-Reinforcement-Learning-Policy-Optimization-GRPO]].
## Limitations
- Human preference data is expensive and inconsistent.
- Reward models can be gamed, especially under heavy optimisation pressure.
- PPO-style RLHF is complex, with many moving parts: policy model, reward model, critic, reference model, KL control, sampling, and advantage estimation.
- The learned reward may reflect annotator biases or unclear labelling guidelines.
- Alignment to preferences does not guarantee truthfulness, robustness, or deep understanding.

