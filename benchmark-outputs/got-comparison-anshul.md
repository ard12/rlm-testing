# Pair 7 Comparison: Game of Thrones Knowledge Extraction

## Task Name
Factual QA with Negative Tool Constraints

## LLM Summary
- **Script**: `llm-test/test_llm.py`
- **Result**: FAILED (Syntax Error)
- The baseline LLM script failed immediately with `NameError: name 'cat' is not defined`. This occurred because the Python script contained raw bash heredoc syntax (`cat > test_llm.py << 'EOF'`), rendering it invalid Python code.

## RLM Summary
- **Script**: `rlm-test/test_got.py`
- **Result**: STRONG COMPLETION
- The RLM agent successfully digested the Game of Thrones context directly.
- The prompt restricted the agent from using `llm_query` and demanded a direct extraction using Python code. The RLM printed the context variable to its working memory, read through it, extracted Jon Snow as the main character and Sansa as the decisive ally, and used Python variables to format the exact string expected.
- It perfectly handled the `FINAL_VAR` binding mechanism to output the result.
- Wall time: 5.1s | Total Tokens: 6,263

## Which One Performed Better
**RLM performed better on this pair.**
- The LLM baseline was entirely non-functional due to a severe script authoring bug (bash inside Python).
- RLM successfully navigated its constraints, used Python code correctly, and successfully analyzed the raw text without relying on sub-query tools, outputting a precise and grounded answer.

## Hallucination / Grounding Note
- **RLM**: Excellent grounding. Despite limitations, the agent directly printed the sandbox payload, analyzed it, correctly deduced Sansa Stark's significance based strictly on the text ("Her action was the single most decisive factor"), and formatted the response properly.

## Cost / Latency Note
- **LLM**: 0.1s (crashed immediately).
- **RLM**: ~5.1s wall time. ~6.2k tokens over 2 iterations. 

## One-Line Paper Takeaway
When tasked with extracting narrative facts within restrictive environments, recursive agents can dynamically adapt their reasoning loop to inspect their sandbox context directly, successfully bypassing constraints that would otherwise limit standard zero-shot prompts.
