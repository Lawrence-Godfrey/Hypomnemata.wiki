# WordPiece Tokenisation

WordPiece is a subword tokenisation algorithm developed by Google. It is very similar to BPE but differs significantly in how it chooses which pairs to merge.
### Algorithm
Like BPE, WordPiece starts with a vocabulary of characters and iteratively merges them. However, instead of merging the *most frequent* pair, WordPiece merges the pair that **maximises the likelihood** of the training data when added to the vocabulary.

1.  **Initialise**: Start with a base vocabulary of characters.
2.  **Build Language Model**: Train a simple unigram language model on the current vocabulary.
3.  **Score Pairs**: For every possible pair of adjacent units $(x, y)$ , calculate a score based on:
    $$ \text{Score}(x, y) = \frac{\text{freq}(xy)}{\text{freq}(x) \times \text{freq}(y)} $$
    This score represents the mutual information between the two units. It favours pairs where the combined unit $xy$ appears much more frequently than we would expect if $x$ and $y$ were independent.
4.  **Merge**: Merge the pair with the highest score.
5.  **Repeat**: Continue until the desired vocabulary size is reached.
### Key Differences from BPE
-   **Selection Criterion**: BPE uses raw frequency. WordPiece uses a likelihood/probabilistic metric (essentially mutual information).
-   **Impact**: WordPiece tends to choose merges that are more "surprising" or strongly correlated, rather than just very common. For example, if "th" is very common but "t" and "h" are also individually very common, BPE might merge them, but WordPiece might prioritise a rarer pair like "q" + "u" if they almost always appear together.
### Pros and Cons
**Pros:**
-   **Efficiency**: Often achieves better compression (higher likelihood) for a given vocabulary size compared to BPE.
-   **Semantics**: Can sometimes capture more meaningful subwords by considering independence.
**Cons:**
-   **Complexity**: More computationally expensive to train than BPE because of the likelihood calculation at each step.
### Famous Models
-   **BERT**: Uses WordPiece (with a vocabulary of ~30k tokens).
-   **DistilBERT**: Inherits WordPiece from BERT.
-   **Electra**: Uses WordPiece.
