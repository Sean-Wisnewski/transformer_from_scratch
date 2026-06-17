# Parked Questions — Transformer Deep Dive

A running list of topics flagged to return to later.

---

## 🔖 RoPE (Rotary Position Embeddings) — TO REVISIT

**The question to come back to:**
How does RoPE actually work, and *why* does it resolve the length-extrapolation
problem that vanilla sinusoidal / learned absolute positional encodings suffer from?

**The hook (why it's worth the trip):**
- RoPE encodes **absolute** position in a way that makes **relative** position
  fall out *automatically* — an elegant two-birds-one-stone trick.
- Mechanism: it *rotates* the Q and K vectors by a position-dependent angle, so
  the attention score between two tokens ends up depending on their relative
  distance rather than their absolute indices.
- This directly targets the extrapolation failure we diagnosed: why a model
  trained up to length N degrades when asked to handle much longer sequences.
- It powers most modern open LLMs (the LLaMA family and many others).

**Natural follow-ups once we cover the basics:**
- Position interpolation
- NTK-aware scaling
- YaRN
- How these enable the very large context windows in current models.

**Where this came up:**
While discussing (1) why fixed sinusoidal PE doesn't require a gradient, and
(2) why fixed PE still extrapolates poorly to sequences longer than those seen
during training.