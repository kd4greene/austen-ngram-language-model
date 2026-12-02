# Writing Like Jane Austen: An N-Gram Language Model with Beam Search

A probabilistic **language model trained on Jane Austen's novels** (the NLTK Austen corpus) that generates new sentences in her style. It builds, from the ground up, the core ideas behind modern LLM decoding: next-token probabilities, temperature, perplexity, and beam search.

## What I built
1. **Bigram + trigram model** with backoff, after checking that the corpus follows **Zipf's law**
2. **Temperature sampling:** generated sentences at T = 0.2, 1.0, and 5.0
3. **Evaluation:** average log probability and **perplexity**, computed in log space to avoid underflow
4. **Beam search** decoding, compared against sampling

## Findings
- **Low temperature (0.2)** gives fluent but repetitive text that loops on common phrases, with the lowest perplexity
- **High temperature (5.0)** gives diverse but incoherent text with very high perplexity
- **Beam search** produced the most coherent sentences and the lowest perplexity, but with far less variety: the beams tend to share one high-probability prefix

> *Generated at T = 0.2:* "I am sure I do not know what to do."
> *Generated at T = 1.0:* "She will write it into the circle of his nephew."

**Why it matters:** temperature, perplexity, and beam search are the same controls used to decode every modern LLM.

**Skills:** language modeling · NLTK · sampling strategies · perplexity · beam search

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
