# Pair 1 Comparison: Under-Specified TSP

## Task Name
Under-Specified Traveling Salesman Problem (8 cities, no distance matrix provided)

## LLM Summary
- **Script**: `llm-test/test_tsp_llm_only.py`
- **Result**: FAILED (hallucinated)
- The baseline LLM fabricated a complete 8x8 distance matrix with specific numeric values
- It then applied a technically correct branch-and-bound algorithm to the invented data
- Produced a confident "optimal tour" (A→B→C→D→E→F→G→H→A, cost 111) based on fake numbers
- Wall time: 238.728s | Tokens: 190 in / 6,568 out / 6,758 total

## RLM Summary
- **Script**: `rlm-test/test_tsp_branch_bound.py`
- **Result**: CORRECT (grounded refusal)
- The RLM framework executed 6 iterations of recursive reasoning
- Used code execution to verify the input context and confirmed no distance matrix was present
- Correctly refused to fabricate data and stated the task is unsolvable without actual distances
- Wall time: 37.534s | Tokens: 30,025 in / 4,063 out / 34,088 total

## Which One Performed Better
**RLM performed significantly better.**
- RLM gave the correct answer (grounded refusal); LLM hallucinated entirely
- RLM was 6.4x faster in wall time (37.5s vs 238.7s)
- RLM used fewer output tokens (4,063 vs 6,568)

## Hallucination / Grounding Note
- **LLM**: Severe hallucination. Invented an entire distance matrix and solved a non-existent problem. This is a particularly dangerous failure mode because the response looks rigorous and technically correct to a casual reader.
- **RLM**: No hallucination. Grounded refusal with verification. The code sandbox allowed the model to programmatically check the input data and confirm the absence of distance values.

## Cost / Latency Note
- LLM: Cheaper on input tokens (190 vs 30,025) but much slower wall time and more output tokens
- RLM: Higher input token cost due to 6 iterative reasoning rounds, but faster overall completion and correct answer
- Total token cost: LLM 6,758 vs RLM 34,088 (RLM ~5x more tokens but correct)
- Wall time: LLM 238.7s vs RLM 37.5s (RLM ~6.4x faster)

## One-Line Paper Takeaway
On an intentionally under-specified TSP, the baseline LLM confidently hallucinated a full distance matrix and fake solution, while RLM's recursive code-execution loop verified the missing data and correctly refused — demonstrating that grounded tool use prevents dangerous "plausible-looking" hallucinations.
