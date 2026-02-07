SentencePiece is a tokenisation library and technique developed by Google that addresses several limitations of previous methods like BPE and WordPiece, particularly regarding language independence and whitespace handling.
### The Problem it Solves
Traditional tokenisers (like the original BPE implementation) often rely on pre-tokenisation steps that split text by spaces. This is problematic for:
1.  **Languages without spaces**: Chinese, Japanese, Thai, etc., do not use spaces to separate words.
2.  **Reversibility**: Splitting by space and then tokenising often loses the information about where the spaces originally were (e.g., was it one space or two?).
### How it Works
SentencePiece treats the input text as a **raw stream of Unicode characters**, including whitespace.
1.  **Lossless Tokenisation**: It replaces whitespace with a special symbol (usually `_` or U+2581) and treats it like any other character. This allows the original text to be perfectly reconstructed from the tokens (detokenisation is just `replace('_', ' ')`).
2.  **Algorithms**: SentencePiece is a library that can implement two main algorithms:
    *   **BPE**: The standard Byte Pair Encoding algorithm.
    *   **Unigram Language Model**: A probabilistic algorithm that starts with a massive vocabulary and iteratively *prunes* the least useful tokens to minimise a loss function.
### Unigram vs. BPE Mode
While SentencePiece supports BPE, it is often associated with the **Unigram** algorithm.
-   **BPE (Bottom-up)**: Starts small and merges.
-   **Unigram (Top-down)**: Starts with a huge set of potential substrings and removes the ones that contribute least to the overall likelihood of the data.
### Pros and Cons
**Pros:**
-   **Language Agnostic**: Works natively on any language, including those without spaces.
-   **Lossless**: Preserves whitespace information perfectly.
-   **End-to-End**: No language-specific pre-processing logic is required.
**Cons:**
-   **Training Time**: The Unigram algorithm can be slower to train than simple BPE.
### Famous Models
-   **T5 (Text-to-Text Transfer Transformer)**: Uses SentencePiece.
-   **ALBERT**: Uses SentencePiece.
-   **XLM-R**: Uses SentencePiece for multilingual support.
-   **Llama**: Uses SentencePiece (BPE implementation).
