# Run Metadata
- Repo: https://github.com/ard12/rlm
- Branch: anshul-benchmark-findings
- Script: llm-test/llm-test for long context problem - same as rlm , just modified for llm
- Timestamp: 2026-04-01T05:01:41+0530
- Command: python "llm-test/llm-test for long context problem - same as rlm , just modified for llm"
- Status: success

# Environment Snapshot
- Python version: 3.14.3
- Active virtualenv: D:\RLM\benchmark_run\rlm\.venv
- Provider/model: gemini-2.5-flash

# Raw Output
```text
STDOUT:

======================================================================
ANSWER
======================================================================
A1: 7
A2: 7
A3: 7
A4: This is the active production configuration as of 2025-01-09.
A5: Since FAILOVER_ENABLED is false for AuthProxy-Primary, if it fails, there is no automatic failover.

======================================================================
LATENCY BREAKDOWN
======================================================================
  Total wall time:    1.361s
  LLM call time:      1.361s
  Overhead:           0.000s

======================================================================
TOKEN USAGE
======================================================================
  Model:             gemini-2.5-flash-lite
  Input tokens:      1,443
  Output tokens:     69
  Total tokens:      1,512

  ────────────────────────────────────────
  THROUGHPUT
  ────────────────────────────────────────
  Output tokens/sec:   50.7 tok/s
  ms per output token: 19.7 ms/tok
  Total tokens/sec:    1111.1 tok/s
======================================================================


STDERR:
D:\RLM\benchmark_run\rlm\llm-test\llm-test for long context problem - same as rlm , just modified for llm:4: FutureWarning: 

All support for the `google.generativeai` package has ended. It will no longer be receiving 
updates or bug fixes. Please switch to the `google.genai` package as soon as possible.
See README for more details:

https://github.com/google-gemini/deprecated-generative-ai-python/blob/main/README.md

  import google.generativeai as genai

```

# Metrics
- Actual Wall time (Python run): 4.491s
- Computed/Reported Wall time: 1.361s


# Notes
Execution finished successfully.
