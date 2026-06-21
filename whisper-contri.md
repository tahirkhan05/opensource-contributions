# What I Contributed to OpenAI Whisper — Explained Simply

Whisper is OpenAI's open-source speech recognition system. It listens to audio
and converts it to text. It has 103,000 stars on GitHub and is used by
thousands of developers worldwide.

I submitted 3 pull requests (PRs) — each one fixes a real problem in the code.

---

## PR 1 — The Hallucination Loop Bug

**Link:** https://github.com/openai/whisper/pull/2795

### What was happening to users?

When Whisper transcribed long audio files, it would sometimes get stuck
repeating the same phrase forever:

> "Thank you. Thank you. Thank you. Thank you. Thank you..."

or

> "Uh, uh, uh, uh, uh, uh, uh..."

This made Whisper useless for long recordings like podcasts, lectures, or
meetings. It was the most complained-about bug in the entire repo.

### Why was it happening?

Whisper has a safety mechanism: if it detects bad output, it retries with
more randomness (higher "temperature") to get a better result. This is called
a "fallback".

There are two ways it detects bad output:
1. **Repetition detector** — if the output is too repetitive (compression ratio is high), set retry = True
2. **Low confidence detector** — if the model isn't confident in its output (low avg_logprob), set retry = True

But there was also a "silence guard" that said: "if the model thinks this
is silence AND confidence is low, don't bother retrying — it's just a quiet
part of the audio."

**The bug:** the silence guard ran AFTER the repetition detector had already
said "retry!" and it reset the retry flag to False — unconditionally. So
even when the model was clearly in a repetition loop, the silence guard
killed the retry. The loop never broke.

### What I fixed

I added one condition to the silence guard: only cancel the retry if the
output is NOT already flagged as a repetition loop. If it's a repetition
loop, it is definitely not silence — retry must happen.

### The code change (4 lines added)

```python
# BEFORE — silence guard fires even during repetition loops
if (
    no_speech_threshold is not None
    and decode_result.no_speech_prob > no_speech_threshold
    and logprob_threshold is not None
    and decode_result.avg_logprob < logprob_threshold
):
    needs_fallback = False  # silence

# AFTER — silence guard is blocked when compression_ratio is high
if (
    no_speech_threshold is not None
    and decode_result.no_speech_prob > no_speech_threshold
    and logprob_threshold is not None
    and decode_result.avg_logprob < logprob_threshold
    and (
        compression_ratio_threshold is None
        or decode_result.compression_ratio <= compression_ratio_threshold
    )
):
    needs_fallback = False  # silence
```

---

## PR 2 — Wrong Language Code for Javanese

**Link:** https://github.com/tahirkhan05/whisper-contribution/pull/new/fix/javanese-language-alias

### What was happening to users?

If a user tried to transcribe Javanese audio using the correct language code:

```bash
whisper audio.mp3 --language jv
```

They got an error. Whisper did not recognise "jv".

### Why was it happening?

Whisper has a dictionary mapping language codes to language names.
Javanese was stored under the key "jw" — which is **not** a real language
code. The correct ISO 639-1 standard code for Javanese is "jv".

The tricky part: you cannot simply rename "jw" to "jv" in the main
dictionary, because the AI model inside Whisper was trained using the token
`<|jw|>`. Renaming the key would make the model unable to find Javanese
at all — it would crash.

Someone else (PR #2669) tried to fix this by just renaming it, which was
the wrong approach. A maintainer named ryanheise explained why it would break.
That PR is still sitting there unfixed.

### What I fixed

Instead of renaming, I added "jv" as an **alias** that quietly maps to "jw"
behind the scenes. This is the same pattern Whisper already uses for other
language aliases (e.g. "burmese" maps to "my", "flemish" maps to "nl").

Now `--language jv` works, `--language jw` still works, and the model token
is untouched.

### The code change (1 line added)

```python
TO_LANGUAGE_CODE = {
    ...existing entries...
    "jv": "jw",  # ISO 639-1 code for Javanese; model token stays <|jw|>
}
```

---

## PR 3 — No Way to Track Transcription Progress

**Link:** https://github.com/tahirkhan05/whisper-contribution/pull/new/feat/progress-callback

### What was happening to users?

Whisper shows a progress bar in the terminal while it transcribes. But if you
are building an application — say a web app or a desktop app — you have no
way to know how far along Whisper is. You cannot read a terminal progress bar
from inside your code.

Developers were asking for this in multiple open PRs (#2469, #2625) but those
PRs had no tests and were incomplete.

### What I fixed

I added an optional `progress_callback` parameter to the main `transcribe()`
function. Developers can pass their own function and Whisper will call it
after each chunk of audio is processed, telling them the current position
and total length.

### The code change

```python
# You can now do this:
def show_progress(current, total):
    percent = current / total * 100
    print(f"Progress: {percent:.0f}%")

result = whisper.transcribe(model, "audio.mp3", progress_callback=show_progress)
```

If you don't pass a callback, nothing changes — fully backward compatible.

---

## Tests I Wrote

For all 3 fixes I wrote automated tests in `tests/test_fixes.py`. These are
small programs that check the fixes work correctly without needing to download
any AI model. Anyone can run them with:

```bash
pytest tests/test_fixes.py -v
```

Tests are important because:
- They prove the fix actually works
- They prevent someone else from accidentally breaking it later
- Maintainers are much more likely to accept a PR that has tests

---

## Why These Were Not Fixed by OpenAI Already

Whisper is essentially in maintenance mode. OpenAI moved on to building
Whisper v3 and the commercial API. The GitHub repo has ~280 open pull
requests and the core maintainers are not actively reviewing. These bugs
were known, reported, and sitting unfixed — some since 2023.

This is exactly why contributing here makes sense: the problems are real,
the fixes are correct, and no one from OpenAI was going to do it.

---

## Summary

| PR | File changed | Lines changed | Problem solved |
|---|---|---|---|
| Hallucination loop | `whisper/transcribe.py` | +4 lines | Whisper getting stuck in repetition loops |
| Javanese language code | `whisper/tokenizer.py` | +1 line | `--language jv` crashing |
| Progress callback | `whisper/transcribe.py` | +6 lines | No way to track progress in applications |
