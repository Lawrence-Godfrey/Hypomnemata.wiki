**The Lottery Ticket Hypothesis** (introduced by Frankle & Carbin in 2018) posits that a randomly initialised, dense neural network contains a subnetwork (a "winning ticket") whose original initial weights are unusually well-suited to the task. When this subnetwork is trained in isolation, starting from those same initial weights, it can match the test accuracy of the fully trained dense network after training for at most the same number of iterations.
### What is the "original network"?
The "original network" is the full, dense parent network. It begins randomly initialised, then it is trained normally for some number of steps. The winning ticket is not compared against the untrained random network. It is compared against this trained dense model.

So the timeline is:
1. Randomly initialise a large dense network.
2. Train the dense network for $T$ iterations and record its test accuracy.
3. Identify a sparse subnetwork inside it, usually by pruning low-magnitude weights.
4. Reset the remaining weights in that subnetwork back to the values they had at initialisation.
5. Train only that subnetwork. The hypothesis says it can reach comparable test accuracy in at most $T$ iterations.

The key claim is therefore not that an untrained random network performs well. It is that the initial random draw already contained a smaller trainable structure whose particular initial weights made it capable of learning as effectively as the larger model.
### Core Idea
The hypothesis suggests that we can prune large, over-parameterised networks significantly without losing performance, provided we retain the specific subset of weights (and their initial values) that naturally happened to be well-suited to the task. 

Finding these "winning tickets" usually requires training the full network, pruning the smallest weights, and then resetting the remaining weights to their original initialisation (a process known as Iterative Magnitude Pruning).
### Implications
- **Over-parameterisation:** Explains why vastly over-parameterised models are easier to train. A larger network simply "buys more lottery tickets," increasing the probability of containing a winning subnetwork.
- **Efficiency:** If winning tickets could be identified *before* training, it would vastly reduce the computational cost of training deep neural networks.