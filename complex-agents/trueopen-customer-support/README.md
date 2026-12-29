# TrueOpen Customer Support Voice Agent

A multi-turn English customer support voice agent built with [LiveKit Agents](https://docs.livekit.io/agents/), combining standard STT plugins with [TrueOpen](https://llm.trueopen.ai/v1) OpenAI-compatible LLM and TTS endpoints.

| Stage | Provider / Plugin | Default Model |
| --- | --- | --- |
| Speech-to-Text (STT) | `livekit-plugins-deepgram` (or `livekit-plugins-openai`) | `nova-3` (`en`) |
| Language Model (LLM) | `livekit-plugins-openai` -> TrueOpen (`https://llm.trueopen.ai/v1`) | `huihui-ai/huihui-qwen3.8-27b-abliterated` |
| Text-to-Speech (TTS) | `livekit-plugins-openai` -> TrueOpen (`https://llm.trueopen.ai/v1`) | `qwen/qwen3-tts-1.7b` (voice `alloy`, 24 kHz PCM) |
| Voice Activity Detection | `livekit-plugins-silero` | Silero VAD (barge-in enabled) |

> **Demo data notice:** All customer accounts, orders, and tickets in `src/support_desk.py` are synthetic in-memory fixtures for demonstration only.

## Key Implementation Details

1. **Low-TTFT LLM configuration (`enable_thinking=False`)**
   `create_trueopen_llm()` configures `openai.LLM` with:
   ```python
   extra_body = {"chat_template_kwargs": {"enable_thinking": False}}
   ```
   This disables reasoning preambles on `huihui-ai/huihui-qwen3.8-27b-abliterated` so spoken replies begin streaming immediately.

2. **Strict TrueOpen TTS input chunking (`<= 200 chars` AND `<= 600 UTF-8 bytes`)**
   TrueOpen's `qwen/qwen3-tts-1.7b` endpoint rejects any `/v1/audio/speech` input exceeding 200 Unicode characters or 600 UTF-8 bytes with HTTP 400. `src/trueopen_tts.py` provides:
   - `chunk_tts_text()` — sentence-aware splitting with automatic fallback to clause, word, and UTF-8 code-point boundaries (preserving every character safely, including multi-byte characters).
   - `BoundedSentenceTokenizer` — streaming tokenizer used by `tts.StreamAdapter` so LLM tokens synthesize sentence-by-sentence with low time-to-first-audio (TTFA).
   - `TrueOpenTTS` — serialized wrapper around `openai.TTS` (`response_format="pcm"`, 24 kHz) using an `asyncio.Lock` so overlapping chunks never collide.

3. **Multi-turn conversation & barge-in (interruption)**
   `AgentSession` runs with Silero VAD and `turn_handling={"interruption": {"enabled": True, ...}}`. When the caller speaks over the agent, LiveKit cancels the active TTS stream immediately and processes the new turn.

4. **Single-concurrency TTS constraint (important)**
   TrueOpen's hosted `qwen/qwen3-tts-1.7b` endpoint enforces **single-concurrency site-wide** and returns HTTP 429 (`capacity_exceeded`) if multiple synthesis requests run simultaneously. Because of this limit:
   - This demo serializes its own TTS requests and disables `preemptive_generation` so it never triggers self-inflicted 429 errors.
   - This setup is intended for **single-stream / single-caller demos and local evaluation**, not high-concurrency production call centers.

## Prerequisites

- Python 3.10+ (3.12 recommended) and [uv](https://docs.astral.sh/uv/)
- A **TrueOpen API key** (`TRUEOPEN_API_KEY`) for LLM + TTS
- An **STT API key**:
  - `DEEPGRAM_API_KEY` (default, `STT_PROVIDER=deepgram`), or
  - `OPENAI_API_KEY` (set `STT_PROVIDER=openai`)
- **LiveKit credentials** (`LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`) if connecting via WebRTC room mode (`dev` / `start`)

## Quick Start

```bash
cd complex-agents/trueopen-customer-support
uv sync --dev
cp .env.example .env.local
# Fill in TRUEOPEN_API_KEY, DEEPGRAM_API_KEY (or OPENAI_API_KEY),
# and LIVEKIT_URL / LIVEKIT_API_KEY / LIVEKIT_API_SECRET for room mode.
```

Run in terminal console mode (no LiveKit room required):

```bash
uv run python src/agent.py console
```

Or register the worker with a LiveKit room:

```bash
uv run python src/agent.py dev
```

### Sample Demo Prompts

Use the built-in synthetic fixtures in `src/support_desk.py`:

- *"Hi, I was charged twice for my monthly subscription. My email is alex.chen@example.com."* -> calls `lookup_account`, `lookup_order`, and `process_refund` for `ORD-1043`.
- *"Can you check order ORD-2019 for jordan.taylor@example.com?"* -> calls `lookup_order` and offers `create_support_ticket` since it is outside the 30-day window.
- Interrupt the agent mid-sentence to verify immediate barge-in cancellation.

### Supported TTS Voices

`qwen/qwen3-tts-1.7b` accepts standard OpenAI voice aliases (`alloy`, `nova`, `echo`, `fable`, `onyx`, `shimmer`, `ash`, `ballad`, `coral`, `sage`, `verse`) as well as built-in preset speakers (`vivian`, `serena`, `ryan`, `aiden`, `uncle_fu`, `ono_anna`, `sohee`, `dylan`, `eric`). Set `TRUEOPEN_TTS_VOICE` in `.env.local` to customize.

## Verification & Tests

Run the offline unit and headless session test suite (requires no external API keys and opens no listening ports):

```bash
uv run ruff check .
uv run ruff format --check .
uv run pytest -v
```
