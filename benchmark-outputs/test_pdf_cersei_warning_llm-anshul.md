# Run Metadata
- Repo: https://github.com/ard12/rlm
- Branch: anshul-benchmark-findings
- Script: llm-test/test_pdf_cersei_warning.py
- Timestamp: 2026-04-01T05:03:20+0530
- Command: python "llm-test/test_pdf_cersei_warning.py"
- Status: failed (non-zero)

# Environment Snapshot
- Python version: 3.14.3
- Active virtualenv: D:\RLM\benchmark_run\rlm\.venv
- Provider/model: gemini-2.5-flash

# Raw Output
```text
STDOUT:
Uploading PDF: D:\RLM\benchmark_run\rlm\GOT.pdf ...


STDERR:
D:\RLM\benchmark_run\rlm\llm-test\test_pdf_cersei_warning.py:4: FutureWarning: 

All support for the `google.generativeai` package has ended. It will no longer be receiving 
updates or bug fixes. Please switch to the `google.genai` package as soon as possible.
See README for more details:

https://github.com/google-gemini/deprecated-generative-ai-python/blob/main/README.md

  import google.generativeai as genai
Traceback (most recent call last):
  File "D:\RLM\benchmark_run\rlm\llm-test\test_pdf_cersei_warning.py", line 20, in <module>
    uploaded_file = genai.upload_file(
        path=pdf_path,
        mime_type="application/pdf",
        display_name="GOT.pdf",
    )
  File "D:\RLM\benchmark_run\rlm\.venv\Lib\site-packages\google\generativeai\files.py", line 85, in upload_file
    response = client.create_file(
        path=path, mime_type=mime_type, name=name, display_name=display_name, resumable=resumable
    )
  File "D:\RLM\benchmark_run\rlm\.venv\Lib\site-packages\google\generativeai\client.py", line 116, in create_file
    media = googleapiclient.http.MediaFileUpload(
        filename=path, mimetype=mime_type, resumable=resumable
    )
  File "D:\RLM\benchmark_run\rlm\.venv\Lib\site-packages\googleapiclient\_helpers.py", line 130, in positional_wrapper
    return wrapped(*args, **kwargs)
  File "D:\RLM\benchmark_run\rlm\.venv\Lib\site-packages\googleapiclient\http.py", line 594, in __init__
    self._fd = open(self._filename, "rb")
               ~~~~^^^^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: 'D:\\RLM\\benchmark_run\\rlm\\GOT.pdf'

```

# Metrics
- Actual Wall time (Python run): 3.763s



# Notes
(Script failed or timed out)
