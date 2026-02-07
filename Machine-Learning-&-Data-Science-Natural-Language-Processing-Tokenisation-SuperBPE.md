**SuperBPE** refers to a tokenisation method introduced in the paper [SuperBPE: Space Travel for Language Models](https://arxiv.org/pdf/2503.13423) (Liu et al., 2025). It challenges the fundamental assumption of traditional tokenisers that tokens must be **subwords** (contained within word boundaries).
### Core Concept: "Superwords"
Standard tokenisers ([[Machine-Learning-&-Data-Science-Natural-Language-Processing-Tokenisation-Byte-Pair-Encoding]], [[Machine-Learning-&-Data-Science-Natural-Language-Processing-Tokenisation-WordPiece]]) pre-tokenise text by splitting on whitespace, forcing tokens to be either whole words or parts of words (e.g., "ing", "un"). They rarely cross word boundaries.

SuperBPE introduces **"Superwords"**: tokens that can span across multiple words, including the spaces between them.
-   **Traditional**: `[" in", " the", " house"]`
-   **SuperBPE**: `[" in the", " house"]`
### Mechanism
SuperBPE modifies the pre-tokenisation curriculum. Instead of strictly enforcing word boundaries, it allows the BPE merge operations to cross these boundaries when it is statistically efficient to do so. This allows the model to learn common multi-word phrases (idioms, frequent collocations) as single atomic tokens.
### Benefits
1.  **Higher Compression**: By capturing multi-word phrases as single tokens, it reduces the sequence length required to represent a text.
2.  **Context Awareness**: "Superwords" inherently capture local context (e.g., "New York" as one token vs two), potentially aiding the model's understanding.
3.  **Performance**: The paper demonstrates improvements in downstream language modelling tasks compared to standard BPE.
