# Serve Protocol RPC Interface

> 44 nodes

## Key Concepts

- **effort_default.py** (16 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **judge_fallback.py** (11 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **Any** (9 connections)
- **.async_post_call_success_hook()** (8 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **.async_pre_call_hook()** (8 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **_get()** (6 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **Any** (6 connections)
- **native_with_default()** (5 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **with_default()** (5 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **judge_request()** (5 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **refused()** (5 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **send_again()** (4 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **highest()** (4 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **judged()** (4 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **server_tools()** (4 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **takes_level()** (4 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **fallback_of()** (4 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **EffortDefault** (3 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **JudgeFallback** (3 connections) — `ple-main/kit/model_proxy/judge_fallback.py`
- **gemini_level()** (3 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **no_web_access()** (3 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **supported()** (3 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **litellm_integrations** (2 connections)
- **Returns whether `model` takes a thinking level rather than a budget. Args:…** (1 connections) — `ple-main/kit/model_proxy/effort_default.py`
- **Maps a reasoning effort to the Gemini thinking config LiteLLM sends. This is…** (1 connections) — `ple-main/kit/model_proxy/effort_default.py`
- *... and 19 more nodes in this community*

## Relationships

- [Custom OpenAI Agent Harness](Custom_OpenAI_Agent_Harness_13.md) (4 shared connections)
- [Sample Submissions Taskbridge](Sample_Submissions_Taskbridge_3.md) (1 shared connections)
- [Sample Submissions Local](Sample_Submissions_Local_12.md) (1 shared connections)

## Source Files

- `ple-main/kit/model_proxy/effort_default.py`
- `ple-main/kit/model_proxy/judge_fallback.py`

## Audit Trail

- EXTRACTED: 75 (99%)
- INFERRED: 1 (1%)
- AMBIGUOUS: 0 (0%)

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*