# Pair 3 Comparison: Long Context AuthProxy Q&A

## Task Name
Querying a Large Raw Text Config (AuthProxy Production Config)

## LLM Summary
- **Script**: `llm-test/llm-test for long context problem...`
- **Result**: STRONG COMPLETION 
- Successfully read the raw production configuration string and correctly parsed the topology structure.
- Answered all 5 questions correctly (e.g. `A1: 7`, `A2: 7`, `A3: 7`, `FAILOVER_ENABLED is false`).
- Wall time: 1.36s | Total Tokens: 1,512

## RLM Summary
- **Script**: `rlm-test/test_long_context_authproxy.py`
- **Result**: FAILED (Sandbox Setup Bug)
- The RLM agent failed to process the request because the `context` variable was not defined in the REPL sandbox environment.
- RLM executed `print(context)` and `SHOW_VARS()` but couldn't find it. It ultimately generated a grounded refusal stating missing context.
- **Root Cause Analysis**: The local sandbox payload injector (`local_repl.py`) crashed on Windows when using `open(..., 'r')` without `encoding='utf-8'` to read the context payload. The setup execution failed silently inside the framework, leaving the agent stranded without data.

## Which One Performed Better
**LLM performed better on this pair.**
- The standard LLM easily handled the large context window without environmental bugs and perfectly answered the queries.

## Hallucination / Grounding Note
- **RLM**: Even though it failed, it demonstrated impressive grounding. It wrote code to query the context, observed the `NameError`, tried debugging with `SHOW_VARS()`, and ultimately refused the task logically instead of hallucinating fake config answers.

## Cost / Latency Note
- **LLM**: ~1.36s / 1,512 tokens.
- **RLM**: 3 iterations, 12,604 tokens, 8.2s wall time. Unfair comparison due to engine bug, but highlights RLM token overhead.

## One-Line Paper Takeaway
While direct LLMs effortlessly pull facts from long static contexts, recursive local sandbox approaches can introduce fragile I/O dependencies that stranded the agent without injection data—though the agent correctly grounded its failure rather than hallucinating.
