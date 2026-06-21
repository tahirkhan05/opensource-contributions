# What I Contributed to openai/openai-cookbook — Explained Simply

The OpenAI Cookbook is the official collection of notebooks and guides for
using the OpenAI API. It is one of the most-starred repositories on GitHub
and its content is published at cookbook.openai.com. Contributing here means
your work is read by thousands of developers every day.

I submitted 1 pull request containing 3 new notebooks + a required registry entry.

---

## PR — Three Production-Focused Agents SDK Notebooks

**Link:** https://github.com/openai/openai-cookbook/pull/2815

### What was missing?

The `examples/agents_sdk/` folder had notebooks on memory, voice, parallel
agents, and evaluation — but nothing for:
1. A beginner wanting to learn the SDK from scratch
2. A developer wanting to understand their token costs
3. A developer running Whisper in production at scale

All three of these are extremely common questions from developers. Zero
competing PRs existed for any of them at the time of submission.

---

### Notebook 1 — `getting_started_with_agents_sdk.ipynb`

**What it covers:**

A complete beginner-to-intermediate walkthrough of the Agents SDK in a
single notebook. Every major concept is demonstrated in order:

| Section | What you learn |
|---|---|
| Your first agent | `Agent` + `Runner.run()` |
| Giving agents tools | `@function_tool` decorator |
| Structured outputs | `output_type=PydanticModel` |
| Streaming | `Runner.run_streamed()` |
| Handoffs | Routing between specialized agents |
| Input guardrails | Filtering off-topic or harmful inputs |
| Full example | All of the above combined |

**Why it's needed:** The existing cookbook has `How_to_build_a_tool-using_agent_with_Langchain.ipynb`
(old, Langchain-based) and `Orchestrating_agents.ipynb` (advanced). There
is no single beginner-friendly notebook for the official Agents SDK.

---

### Notebook 2 — `tracking_token_usage_and_costs.ipynb`

**What it covers:**

Token counts are available on every run but most developers don't know how
to use them effectively. This notebook shows five techniques in order of
complexity:

1. **Reading `result.usage`** — the simplest: input/output/total tokens after any run
2. **Cost calculator** — a `calculate_cost()` function with current pricing for all
   major models (gpt-4o, gpt-4o-mini, gpt-4.1, o3, o4-mini, etc.)
3. **Aggregating across pipelines** — manually summing usage when you run multiple
   agents in sequence
4. **Live tracking with `RunHooks`** — observing token usage after every model call
   in real time using the `on_model_response` lifecycle hook
5. **Budget enforcement** — a `BudgetEnforcingHooks` class that raises an error
   and stops the run when cumulative tokens exceed a limit

**Why it's needed:** No cookbook or open PR covered this. Token cost control
is one of the top concerns for teams running agents in production.

---

### Notebook 3 — `whisper_production_transcription_pipeline.ipynb`

**What it covers:**

The existing Whisper notebooks (`Whisper_processing_guide.ipynb`,
`Whisper_prompting_guide.ipynb`) only cover basic usage and prompt tricks.
This notebook covers what you need in production:

| Component | What it does |
|---|---|
| `transcribe_file()` | Single file transcription with a progress callback |
| `transcribe_long_audio()` | Splits files > 25 MB into chunks using pydub, transcribes each, retries failed chunks with exponential backoff |
| `estimate_transcription_cost()` | Estimates USD cost before making API calls ($0.006/min) |
| `process_transcript()` | Agent that extracts structured `MeetingNotes` (summary, action items, decisions, participants) from a raw transcript |
| `transcribe_and_extract()` | Full pipeline combining all of the above |

**Key technical decisions:**
- Uses `io.BytesIO` for chunk export — no temp files written to disk
- Exponential backoff (`2 ** attempt` seconds) on retries
- Failed chunks are marked and noted in output rather than silently dropped
- The post-processing agent uses a Pydantic `output_type` for validated, typed output

---

### Registry Fix (Commit 2)

The Codex review bot flagged that all three notebooks needed entries in
`registry.yaml` to appear on cookbook.openai.com. Added 3 entries with
correct slugs, descriptions, tags, and author info immediately after the
bot comment.

---

## What the Contribution Demonstrates

- Deep knowledge of the Agents SDK (RunHooks, RunResult.usage, function_tool,
  output_type, streaming, handoffs, guardrails)
- Production thinking — not just "how to use it" but "how to use it safely
  and cheaply at scale"
- Responsiveness — fixed the registry issue within minutes of the bot flagging it
- Original work — no competing PRs existed for any of the three topics

---

## Summary

| File | Lines | What it does |
|---|---|---|
| `getting_started_with_agents_sdk.ipynb` | ~280 | Complete beginner guide to the Agents SDK |
| `tracking_token_usage_and_costs.ipynb` | ~310 | 5 techniques for monitoring and controlling token costs |
| `whisper_production_transcription_pipeline.ipynb` | ~330 | Production Whisper pipeline with chunking, retries, progress, cost estimation, and agent post-processing |
| `registry.yaml` | +40 lines | Required entries for cookbook.openai.com publication |
