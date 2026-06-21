# What I Contributed to openai/openai-agents-python — Explained Simply

The OpenAI Agents SDK is the official framework for building AI agents —
programs where one or more AI models work together to complete tasks, call
tools, hand off between each other, and make decisions autonomously. It has
27,000 stars and is actively maintained by the OpenAI team.

I submitted 3 pull requests across examples, documentation, and a new pattern.

| PR | What it does |
|---|---|
| [#3669](https://github.com/openai/openai-agents-python/pull/3669) | ModelBehaviorError handling patterns + self-healing agent |
| [examples/circuit-breaker-pattern](https://github.com/tahirkhan05/openai-agents-python-contribution/tree/examples/circuit-breaker-pattern) | Circuit breaker pattern for agents |
| [examples/fix-missing-docs](https://github.com/tahirkhan05/openai-agents-python-contribution/tree/examples/fix-missing-docs) | Document agents_as_tools_conditional + fix docstring placement |

---

## PR — ModelBehaviorError Handling Patterns + Self-Healing Agent

**Link:** https://github.com/openai/openai-agents-python/pull/3669
**Closes:** https://github.com/openai/openai-agents-python/issues/325

### What was happening to users?

When an agent is running and the AI model does something unexpected — like
trying to call a tool that doesn't exist — the SDK raises an exception called
`ModelBehaviorError`. By default this crashes your entire agent run.

This is surprisingly common:
- Smaller/cheaper models (like gpt-4o-mini) sometimes hallucinate tool names
- Models under heavy load occasionally produce malformed JSON
- Long multi-step agent runs are expensive to restart from scratch

Issue #325 was opened in March 2025 and had 21 upvotes with developers asking:
"How do I handle this without letting it crash everything?"

### Why wasn't it fixed before?

Two competing PRs (#2957 and #3402) tried to add retry logic directly inside
the SDK core. This is risky — it changes the behavior for every user and
requires deep changes to the runner. Neither was merged.

My approach was different: instead of changing the SDK internals, I added
examples showing developers how to handle it in their own code. This is
safer, more flexible, and doesn't require any SDK changes.

### What I added

**File 1: `examples/agent_patterns/model_behavior_error_handling.py`**

Three practical patterns for handling `ModelBehaviorError`:

**Pattern 1 — Return a safe fallback value**
```python
try:
    result = await Runner.run(agent, task)
    return result.final_output
except ModelBehaviorError:
    return "Sorry, I could not retrieve that information right now."
```
Use this when the task is best-effort and a graceful default is acceptable.

**Pattern 2 — Log and re-raise with enriched context**
```python
except ModelBehaviorError as exc:
    raise EnrichedModelError(
        original=exc, task=task, agent_name=agent.name
    ) from exc
```
Use this in production pipelines that need structured error reporting — you
get the original error plus the task and agent name in one clean object.

**Pattern 3 — Retry with a fallback agent**
```python
except ModelBehaviorError:
    result = await Runner.run(fallback_agent, task)
```
When the primary (cheaper) model misbehaves, hand the same task to a more
reliable (larger) model. Costs more but doesn't fail.

---

**File 2: `examples/agent_patterns/self_healing_agent.py`**

A more advanced pattern: when `ModelBehaviorError` is caught, the error
is appended to the conversation as a correction and the run retries —
giving the model a chance to fix its own mistake.

```python
async def run_with_self_healing(task: str) -> str:
    messages = task
    heals_remaining = MAX_SELF_HEALS  # default: 3

    while True:
        try:
            result = await Runner.run(agent, messages)
            return result.final_output
        except ModelBehaviorError as exc:
            if heals_remaining <= 0:
                raise
            heals_remaining -= 1
            correction = f"Your previous response caused an error: {exc.message}\n..."
            messages = f"{task}\n\n[System note: {correction}]"
```

The model sees its own mistake and can self-correct. No full restart needed.

**File 3: `examples/agent_patterns/README.md` (updated)**

Added documentation for both new patterns so developers can discover them.

---

## Why My PR Is Different From The Competing Ones

| Their PRs (#2957, #3402) | My PR (#3669) |
|---|---|
| Add retry logic inside the SDK core | Show developers how to handle it in their own code |
| Modify `run.py`, `exceptions.py` (risky, changes everyone's behavior) | Add examples only (zero risk, opt-in) |
| Requires maintainer design decisions | Pure addition, no design decisions needed |
| Neither merged after months open | Can merge independently of the others |

---

## What PR #3669 Demonstrates

- Understanding of the full SDK architecture (Runner, Agent, function_tool, exceptions)
- Real-world thinking — three patterns for three different use cases
- Original design decisions (the `EnrichedModelError` dataclass, the self-healing loop)
- Responsiveness — fixed a real bug flagged by Codex review within minutes (see below)
- Proper Python async code following the repo's exact style
- Awareness of existing discussions and how to position a PR without duplicating others

### Bug Fixed After Codex Review

The Codex review bot flagged that the self-healing loop was discarding all
completed turns on each retry and restarting from scratch — meaning prior
tool calls would be re-run on every heal attempt, defeating the purpose for
long-running tasks.

The fix uses `exc.run_data.new_items` — the list of `RunItem`s completed
before the error — to build the next input, and appends only the correction
message. Prior work is preserved, not repeated.

```python
completed_items = [item.to_input_item() for item in exc.run_data.new_items]
input = completed_items + [correction]  # resume, don't restart
```

This required understanding `RunErrorDetails`, `AgentsException.run_data`,
and `RunItem.to_input_item()` — internals of the SDK runner.

---

## PR — Circuit Breaker Pattern for Agents

**Branch:** `examples/circuit-breaker-pattern`

### What it solves

When an agent or the API it calls is failing repeatedly, the default behavior
is to keep trying and keep spending tokens on every attempt. A circuit breaker
stops this fast.

### What I added

**`examples/agent_patterns/circuit_breaker.py`**

An `AgentCircuitBreaker` class that wraps `Runner.run()` with three states:

| State | Behavior |
|---|---|
| **CLOSED** | Normal operation. Failures are counted. |
| **OPEN** | Too many failures. Calls are rejected immediately — no API hit, no token spend. |
| **HALF_OPEN** | After cooldown expires, one probe call is let through. Success → CLOSED. Failure → OPEN. |

```python
breaker = AgentCircuitBreaker(
    agent=support_agent,
    failure_threshold=3,   # open after 3 consecutive failures
    cooldown_seconds=10.0, # wait 10s before probing
)

try:
    output = await breaker.run(task)
except CircuitBreakerOpen as exc:
    print(f"Fast-failed: {exc}")  # no API call made
```

**Why useful:**
- Cost control — stop spending tokens on a broken model or tool
- Fault tolerance in parallel agent pipelines
- Agents calling unreliable external APIs

Also updated `README.md` with a full explanation of the pattern.

---

## PR — Document agents_as_tools_conditional + Fix Docstring

**Branch:** `examples/fix-missing-docs`

### What was wrong

`agents_as_tools_conditional.py` demonstrated a useful and non-obvious SDK
feature (`is_enabled` — dynamically enabling/disabling agent tools based on
run context) but was not mentioned anywhere in the README. A developer
reading the docs would never know it existed.

Additionally, the module docstring was placed **after the imports** — a
violation of PEP 257, which requires module docstrings to be the very first
statement in the file.

### What I fixed

1. Added one line to `README.md` next to the other `agents_as_tools` variants:

> *"See `agents_as_tools_conditional.py` for a variant that dynamically enables
> or disables agent tools at runtime using the `is_enabled` parameter, based
> on the run context (e.g. user access level or preference)."*

2. Moved the module docstring to the top of the file (before all imports).

Small change, but it makes the feature discoverable and the file valid Python style.

---

## Summary

| PR | File(s) | What it does |
|---|---|---|
| #3669 | `model_behavior_error_handling.py` (~160 lines) | 3 production patterns for ModelBehaviorError |
| #3669 | `self_healing_agent.py` (~130 lines) | Self-healing retry loop using `exc.run_data` to resume |
| #3669 | `README.md` (+20 lines) | Documents both patterns |
| circuit-breaker | `circuit_breaker.py` (~160 lines) | Full circuit breaker with CLOSED/OPEN/HALF_OPEN states |
| circuit-breaker | `README.md` (+15 lines) | Documents the circuit breaker pattern |
| fix-missing-docs | `README.md` (+1 line) | Makes agents_as_tools_conditional discoverable |
| fix-missing-docs | `agents_as_tools_conditional.py` (docstring move) | PEP 257 compliance |
