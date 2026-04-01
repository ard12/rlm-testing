# Pair 6 Comparison: Exact Quotation Extraction (Cersei Warning)

## Task Name
Long Context Veil Warning Extraction (PDF/Text)

## LLM Summary
- **Script**: `llm-test/test_pdf_cersei_warning.py`
- **Result**: FAILED (Missing Asset)
- The baseline LLM script crashed with `FileNotFoundError: [Errno 2] No such file or directory: 'GOT.pdf'`. The testing harness attempted to upload the raw PDF via the Gemini File API, but the PDF was not tracked in the repository.

## RLM Summary
- **Script**: `rlm-test/test_pdf_cersei_warning.py`
- **Result**: FAILED (Infinite Rambling / Logic Loop)
- The RLM testing harness correctly bypassed the missing PDF by loading the pre-extracted text file (`e72f9f1f181a66887baa7270037c582e.txt`) into the sandbox.
- When tasked with writing Python code to extract a "veiled warning from Cersei" without using `llm_query`, the RLM agent spent over 80 seconds writing an endlessly rambling stream-of-consciousness inside the Python REPL. It tried to invent increasingly complex regex heuristic systems to 'understand' semantic warnings via string logic, rather than just using a simple keyword fuzzy search and analyzing the results. The code output truncated after exceeding ~40,000 characters of logic comments without ever finalizing an answer.

## Which One Performed Better
**Neither performed successfully.** 
- The LLM baseline crashed due to a missing file in the test harness. 
- The RLM failed due to catastrophic overthinking, attempting to implement NLP semantic understanding using standard Python string loops, resulting in a timeout.

## Hallucination / Grounding Note
- **RLM**: Did not hallucinate a fake quote. Instead, it paralyzed itself attempting to build a reliable string-extraction heuristic without access to text embeddings or `llm_query` as artificially constrained by the prompt.

## Cost / Latency Note
- **LLM**: 3.76s (crashed on upload).
- **RLM**: > 84s wall time, truncated tokens. Massive token waste.

## One-Line Paper Takeaway
Imposing strict artificial constraints on recursive agents (e.g., forcing them to use pure Python string operations for semantic extraction) can induce infinite loops of heuristic over-engineering, resulting in massive token waste and task failure on tasks LLMs normally handle natively via attention.
