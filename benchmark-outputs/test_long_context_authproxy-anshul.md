# Run Metadata
- Repo: https://github.com/ard12/rlm
- Branch: anshul-benchmark-findings
- Script: rlm-test/test_long_context_authproxy.py
- Timestamp: 2026-04-01T04:53:54+0530
- Command: python "rlm-test/test_long_context_authproxy.py"
- Status: failed (non-zero)

# Environment Snapshot
- Python version: 3.14.3
- Active virtualenv: D:\RLM\benchmark_run\rlm\.venv
- Provider/model: gemini-2.5-flash

# Raw Output
```text
STDOUT:
Waiting 15 seconds for rate limit to cool down...

┌─ ◆ RLM ━ Recursive Language Model ──────────────────────────────────────────┐
│                                                                             │
│    Backend             gemini                  Environment         local    │
│    Model               gemini-2.5-flash-li…    Max Iterations      3        │
│    Max Depth           1                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘



STDERR:
Traceback (most recent call last):
  File "D:\RLM\benchmark_run\rlm\rlm-test\test_long_context_authproxy.py", line 129, in <module>
    result = agent.completion(prompt)
  File "D:\RLM\benchmark_run\rlm\rlm\core\rlm.py", line 308, in completion
    with self._spawn_completion_context(prompt) as (lm_handler, environment):
         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^
  File "C:\Python314\Lib\contextlib.py", line 141, in __enter__
    return next(self.gen)
  File "D:\RLM\benchmark_run\rlm\rlm\core\rlm.py", line 248, in _spawn_completion_context
    environment: BaseEnv = get_environment(self.environment_type, env_kwargs)
                           ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\RLM\benchmark_run\rlm\rlm\environments\__init__.py", line 42, in get_environment
    return LocalREPL(**environment_kwargs)
  File "D:\RLM\benchmark_run\rlm\rlm\environments\local_repl.py", line 175, in __init__
    self.load_context(context_payload)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^
  File "D:\RLM\benchmark_run\rlm\rlm\environments\local_repl.py", line 364, in load_context
    self.add_context(context_payload, 0)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^
  File "D:\RLM\benchmark_run\rlm\rlm\environments\local_repl.py", line 387, in add_context
    f.write(context_payload)
    ~~~~~~~^^^^^^^^^^^^^^^^^
  File "C:\Python314\Lib\encodings\cp1252.py", line 19, in encode
    return codecs.charmap_encode(input,self.errors,encoding_table)[0]
           ~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
UnicodeEncodeError: 'charmap' codec can't encode characters in position 204-256: character maps to <undefined>

```

# Metrics
- Actual Wall time (Python run): 17.077s



# Notes
(Script failed or timed out)
