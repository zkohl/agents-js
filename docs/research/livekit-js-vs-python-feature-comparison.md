# LiveKit Agents: JS vs Python Feature Comparison

**Date:** 2026-02-26
**JS Version:** `@livekit/agents` v1.0.47
**Python Version:** `livekit-agents` v1.4.3

---

## Executive Summary

The JS agents framework is production-ready at v1.0 but has significantly fewer plugins than Python (20 vs 59). However, JS has stronger observability (OpenTelemetry + Langfuse) and comparable fallback support. The most notable gap is the absence of an **Anthropic/Claude plugin** in JS.

---

## Question 1: Is Anthropic supported as an LLM provider?

### JS: NO

There is no `@livekit/agents-plugin-anthropic` package. The only reference to Anthropic in the entire JS codebase is a **commented-out line** in the fallback adapter example (`examples/src/llm_fallback_adapter.ts:45`):

```typescript
// const tertiaryLLM = new anthropic.LLM({ model: 'claude-3-5-sonnet' });
```

This suggests the feature was considered but not yet implemented.

**Supported JS LLM providers:** OpenAI, Google (Gemini), xAI (Grok), Baseten

### Python: YES

The `livekit-plugins-anthropic` package provides full Claude support including:
- LLM and LLMStream classes
- Tool use / function calling
- ComputerUse and ComputerTool for Claude's computer use capability
- ChatModels enumeration

---

## Question 2: Is LLM fallback supported?

### JS: YES - Full support for LLM and TTS

**LLM FallbackAdapter** (`agents/src/llm/fallback_adapter.ts`):
- Sequential failover through ordered list of LLM providers
- Configurable per-attempt timeout (default: 5s)
- Per-LLM retry count before moving to next provider
- Background health recovery for failed providers
- `llm_availability_changed` event emission
- Option to control retry behavior when chunks already streamed

**TTS FallbackAdapter** (`agents/src/tts/fallback_adapter.ts`):
- Same architecture as LLM fallback
- Automatic audio resampling across providers with different sample rates
- Background recovery with test synthesis

**No STT FallbackAdapter exists in JS.**

A working example exists at `examples/src/llm_fallback_adapter.ts`.

### Python: YES - Full support for LLM, TTS, and STT

Python has FallbackAdapter classes for all three modalities:
- **LLM** (`livekit-agents/livekit/agents/llm/fallback_adapter.py`)
- **TTS** (`livekit-agents/livekit/agents/tts/fallback_adapter.py`) - includes automatic resampling, streaming support
- **STT** (`livekit-agents/livekit/agents/stt/fallback_adapter.py`) - configurable timeout (default: 10s), VAD integration

### Gap: JS is missing STT fallback adapter

---

## Question 3: Is there support for Langfuse / OpenTelemetry?

### JS: YES - First-class OpenTelemetry integration with Langfuse compatibility

OpenTelemetry is a core dependency of `@livekit/agents` with deep integration:

**Dependencies** (from `agents/package.json`):
- `@opentelemetry/api` ^1.9.0
- `@opentelemetry/sdk-trace-node` ^1.28.0
- `@opentelemetry/exporter-trace-otlp-proto` ^0.54.0
- `@opentelemetry/sdk-logs` ^0.54.0
- `@opentelemetry/exporter-logs-otlp-proto` ^0.54.0
- `@opentelemetry/instrumentation-pino` ^0.43.0
- Plus 5 additional OTEL packages

**Telemetry module** (`agents/src/telemetry/`):
- `DynamicTracer` wrapping the OTEL Tracer API with runtime provider swapping
- `setTracerProvider()` for custom `NodeTracerProvider` injection
- `setupCloudTracer()` for automatic LiveKit Cloud observability
- Pino-to-OTEL log bridging
- Full GenAI semantic convention attributes (model name, token usage, TTFT, etc.)
- Trace spans for: LLM calls, TTS synthesis, turn detection, function tool execution, e2e latency

**Langfuse compatibility** (`agents/src/telemetry/trace_types.ts:77-99`):
- Emits unofficial OTEL GenAI attributes recognized by Langfuse:
  - `gen_ai.usage.input_text_tokens`
  - `gen_ai.usage.input_audio_tokens`
  - `gen_ai.usage.input_cached_tokens`
  - `gen_ai.usage.output_text_tokens`
  - `gen_ai.usage.output_audio_tokens`
  - `langfuse.observation.completion_start_time`
- Users can point OTEL traces at Langfuse's OTLP ingestion endpoint for automatic LLM metric collection

### Python: NO

A GitHub code search for `opentelemetry` in `livekit/agents` returned **zero results**. The Python framework does not have OpenTelemetry integration or Langfuse compatibility.

### This is a significant JS advantage over Python.

---

## Question 4: Critical features missing in JS vs Python

### Plugin Coverage (20 JS vs 59 Python)

#### LLM Providers

| Provider | JS | Python |
|----------|:--:|:------:|
| OpenAI | Y | Y |
| Google (Gemini) | Y | Y |
| xAI (Grok) | Y | Y |
| **Anthropic (Claude)** | **N** | Y |
| Groq | N | Y |
| Mistral AI | N | Y |
| NVIDIA | N | Y |
| Fireworks AI | N | Y |
| LangChain | N | Y |
| MiniMax | N | Y |
| Ultravox | N | Y |
| SimpliSmart | N | Y |
| Baseten | Y | Y |

#### STT Providers

| Provider | JS | Python |
|----------|:--:|:------:|
| Deepgram | Y | Y |
| AssemblyAI | N | Y |
| Gladia | N | Y |
| Speechmatics | N | Y |
| Soniox | N | Y |
| Clova | N | Y |
| RTZR | N | Y |
| AWS (Transcribe) | N | Y |
| Azure Speech | N | Y |
| Spitch | N | Y |
| Sarvam | Y | Y |
| ElevenLabs (STT) | Y | Y |
| Cartesia (STT) | Y | Y |

#### TTS Providers

| Provider | JS | Python |
|----------|:--:|:------:|
| ElevenLabs | Y | Y |
| Cartesia | Y | Y |
| OpenAI TTS | Y | Y |
| Deepgram (Aura) | Y | Y |
| Rime | Y | Y |
| Resemble | Y | Y |
| Neuphonic | Y | Y |
| Google TTS | Y | Y |
| LMNT | N | Y |
| Speechify | N | Y |
| Fish Audio | N | Y |
| Camb.ai | N | Y |
| Smallest AI | N | Y |
| Hume | N | Y |
| Sarvam TTS | Y | Y |

#### Avatar / Visual

| Provider | JS | Python |
|----------|:--:|:------:|
| Anam | Y | Y |
| Bey | Y | Y |
| Hedra | Y | Y |
| LemonSlice | Y | Y |
| Tavus | N | Y |
| Bithuman | N | Y |
| Simli | N | Y |
| Avatario | N | Y |
| AvatarTalk | N | Y |
| LiveAvatar | N | Y |
| UpliftAI | N | Y |
| Trugen | N | Y |
| Gradium | N | Y |

#### Other / Utility

| Feature | JS | Python |
|---------|:--:|:------:|
| Browser automation | N | Y |
| Durable execution | N | Y |
| LangChain integration | N | Y |
| NLTK | N | Y |
| FAL (AI media) | N | Y |
| Telnyx (telephony) | N | Y |
| Turn detector plugin | N | Y |
| Async AI | N | Y |
| Inworld | Y | Y |
| Phonic | Y | N |
| Silero VAD | Y | Y |

### Feature-Level Gaps

| Feature | JS | Python | Notes |
|---------|:--:|:------:|-------|
| LLM Fallback | Y | Y | Parity |
| TTS Fallback | Y | Y | Parity |
| **STT Fallback** | **N** | Y | Python only |
| OpenTelemetry | Y | N | **JS only** |
| Langfuse (via OTEL) | Y | N | **JS only** |
| MCP Support | Y | Y | Parity |
| Multi-agent handoff | Y | Y | Parity |
| Semantic turn detection | Y | Y | Parity |
| Tool/function calling | Y | Y | Parity |
| Realtime API (OpenAI) | Y | Y | Parity |
| **Anthropic plugin** | **N** | Y | Python only |
| **LangChain integration** | **N** | Y | Python only |
| **Browser automation** | **N** | Y | Python only |
| **Durable execution** | **N** | Y | Python only |
| RecordingOptions API | ? | Y | Added in Python v1.4.2 |
| AgentTask | Y | Y | Parity |

---

## Summary of Critical Gaps

### High Priority (likely blockers for some users)

1. **No Anthropic/Claude support** - Major LLM provider missing entirely. Users who need Claude must use the Python version.
2. **~39 fewer plugins** - Python has 3x the plugin ecosystem. Notable absences: Groq, Mistral, AWS, Azure, LangChain.
3. **No STT FallbackAdapter** - Python supports fallback for all three modalities; JS only covers LLM and TTS.

### JS Advantages Over Python

1. **OpenTelemetry integration** - First-class OTEL support with comprehensive tracing, logging, and GenAI semantic conventions. Python has none.
2. **Langfuse compatibility** - Automatic LLM metric export via OTEL span attributes. Python has none.
3. **Phonic plugin** - Available in JS but not Python.

### At Parity

- Core voice agent framework (STT + LLM + TTS pipeline)
- LLM and TTS fallback adapters
- MCP support
- Multi-agent handoff
- Semantic turn detection
- Tool/function calling
- OpenAI Realtime API support
