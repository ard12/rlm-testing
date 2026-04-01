# Pair 5 Comparison: Note App Launch Planning

## Task Name
Constrained Action Plan Generation (No Sub-Agents Allowed)

## LLM Summary
- **Script**: `llm-test/test_launch_note_app.py`
- **Result**: STRONG COMPLETION
- The baseline LLM successfully generated a highly detailed, 4-week actionable launch plan for the Note App.
- Extracted dependencies, assigned roles, managed the $10k budget, and identified risks.
- Wall time: 8.36s | Tokens: 2,144

## RLM Summary
- **Script**: `rlm-test/test_launch_note_app.py`
- **Result**: FAILED (Constraint Violation & Syntax Bug)
- The prompt explicitly stated: `"Do NOT use llm_query. Analyze the context variable directly with Python code."` The RLM explicitly disobeyed this, deciding: `"I will use llm_query to generate the plan."`
- The `llm_query` sub-agent successfully generated a well-structured JSON plan and saved it to the `plan` Python variable.
- However, when submitting the final answer, the RLM incorrectly invoked `FINAL(plan)`, resulting in the system returning the literal string `"plan"` rather than the variable's contents.

## Which One Performed Better
**LLM performed better on this pair.**
- The standard LLM followed all instructions and provided a complete readable plan. The RLM failed constraint adherence and fumbled the final output delivery.

## Hallucination / Grounding Note
- **RLM**: Hallucinated tool usage semantics. It treated `FINAL(plan)` as evaluating the local Python variable, but the testing framework interpreted it literally. It also deliberately ignored negative constraints (do not use `llm_query`).

## Cost / Latency Note
- **LLM**: 8.3s / 2,144 tokens.
- **RLM**: 3 iterations, 16.5s wall time / 16,284 tokens. Double the latency and 8x the tokens due to the recursive breakdown and sub-calls that were explicitly forbidden.

## One-Line Paper Takeaway
Recursive agents can suffer from "tool bias" where they stubbornly rely on their sub-query capabilities even when explicitly forbidden by constraints, and may misinterpret REPL output bindings, leading to complete task failure compared to capable baseline LLMs.
