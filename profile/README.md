# Harmonova
<img width="1774" height="887" alt="harmonova-2-" src="https://github.com/user-attachments/assets/29acf51b-efcd-4d1f-92b9-2e620659e868" />


> A **deterministic-first music-theory engine and generative beat composer**, built as a learning vehicle for Spring AI + multi-agent (MCP) architecture. All musical facts are computed by pure Java; the LLM is used **only** for natural-language orchestration — never for deterministic music operations.

Harmonova is a small **polyrepo** of four services. The core theory engine has zero AI/Spring dependencies; an MCP server exposes it as tools; a Spring Boot web app orchestrates two agents (a music tutor and a beat maker) over it with RAG; and an out-of-tree Python service is the sole home for server-side audio/ML.

---

## Architecture at a glance

```
                                 ┌─────────────────────────────┐
        Browser (index.html) ───▶│  harmonova (Spring Boot web) │
        Web Audio / pitch detect │  REST · DTOs · agents · RAG  │
                                 └───────────┬──────────┬───────┘
                          MCP (JSON-RPC)     │          │  HTTP (multipart / JSON)
                                 ┌───────────▼──────┐   │   ┌──────────────────────────────┐
                                 │ harmonova-mcp-   │   └──▶│ harmonova-audio-analysis-     │
                                 │ server (@Tool)   │       │ service (Python / FastAPI)    │
                                 └───────────┬──────┘       │ librosa · torch · MERT-v1-95M │
                                             │              └──────────────────────────────┘
                                 ┌───────────▼──────┐
                                 │  harmonova-core  │  pure Java, no Spring / no AI / no audio
                                 └──────────────────┘
```

**Dependencies point inward only.** `harmonova` and `harmonova-mcp-server` depend on `harmonova-core`; core depends on neither. The Python audio service sits **outside** this graph — the web app reaches it over HTTP through exactly one thin proxy.

---

## Non-negotiable principles

1. **Deterministic work in core, LLM only for NL + orchestration.** Same `BeatParams` + seed → byte-identical `Arrangement`. The deterministic endpoints bypass MCP/LLM entirely.
2. **Dependencies inward.** Core never imports Spring, Spring AI, or web types.
3. **DTOs in web, `@Tool` in mcp-server, pure logic in core.** No cross-layer type leaks.
4. **Core takes `List<Note>`, never audio.** All server-side audio bytes/DSP/ML live exclusively in the Python service.
5. **Every capability can sit behind an MCP server.** New core features should be wrappable as `@Tool`.

---

## The four modules

<details>
<summary><b>🎼 harmonova-core</b> — pure-Java music theory + beat generation engine</summary>

<br>

The authoritative source of every musical fact. **No Spring, no AI, no audio, no randomness beyond a seeded `Random`.**

| Area | Key types |
|------|-----------|
| Domain | `Note` (12-pitch-class enum), `Interval`, `ScaleType`, `ChordQuality` |
| Scales | `ScaleCalculator`, **`ScaleSpeller`** (key-aware letter-name spelling — C minor → `C, D, Eb, F, G, Ab, Bb`, not sharps) |
| Chords | `ChordCalculator`, `ChordProgressionResult` |
| Beat generation | `BeatComposer`, `BeatParams`, `Arrangement`, `Track`, `BeatPattern`, `RhythmGenerator`, `GenreProfile`, `MoodProfile` |
| Melody analysis | `MelodyAnalyzer` (Krumhansl–Schmuckler key finding over `List<Note>`) |
| Export | `MidiExporter` |

**Determinism contract:** `BeatComposer.compose(BeatParams)` is fully deterministic — same genre, mood, bars, seed (+ optional root/scale overrides) → identical `Arrangement`. The `Random` is seeded exclusively from `BeatParams.seed()`.

Repo: `github.com/harmonova/core`

</details>

<details>
<summary><b>🔌 harmonova-mcp-server</b> — MCP tool surface over core</summary>

<br>

Exposes core capabilities as Spring AI `@Tool`s over the **MCP** (Model Context Protocol) transport. **No REST endpoints** — MCP only. Started first (port **8090**) so the web app's MCP client discovers tools eagerly.

- `getScaleNotes(rootNote, scaleType)` → key-correct scale notes (delegates to core's `ScaleSpeller`)
- `getChordProgression(key, style)` → roman numerals + chord names
- …and other beat/theory tools, each a thin wrapper around a pure-core call.

Principle: the LLM never computes music here — tools return **pre-computed** deterministic facts.

Repo: `github.com/harmonova/mcp-server`

</details>

<details>
<summary><b>🌐 harmonova (base)</b> — Spring Boot web app: REST, agents, RAG, LLM routing</summary>

<br>

The orchestration layer and the only place with DTOs and a frontend.

**Deterministic REST (LLM/MCP-free):**
- `POST /api/beat` · `POST /api/analyze-melody` · `POST /api/v1/scales/analyze` · `POST /api/v1/chords/progression`

**Agentic / LLM REST:**
- `POST /api/v1/chat` — single router endpoint; `agent: tutor | beatmaker | auto`
- `POST /api/v1/knowledge/reseed` — manifest-driven RAG corpus (re)ingest
- `GET  /api/v1/llm/models` — per-provider model catalog (BYOK)
- `POST /api/v1/analyze-track` — the **single** multipart audio proxy → Python service

**Agents** (fixed `PLAN → FACTS → RAG → COMPOSE → VERIFY → EMIT` pipeline):
- `MusicTutorAgent` — every musical claim is verified against core facts.
- `BeatMakerAgent` — its own confidence contract; verifies only the harmonic subset (key + progression); genre/mood/groove are convention, never claimed as verified theory.
- `AgentRouter` — keyword heuristic first, single LLM classifier only on ambiguity.

**RAG:** `knowledge.ingest` (HTML → heading-aware chunks → pgvector via **bge-m3**) and `knowledge.retrieve` (dense retrieval + optional cross-encoder rerank). The tutor reads theory chunks; the beatmaker reads a disjoint beat-production slice of the same store.

**LLM routing (BYOK):** `DynamicChatModelFactory` + `RoutingChatModel` route each request to the server-default Ollama model or a user-selected provider (OpenAI / Anthropic / Gemini via OpenAI-compatible endpoints / Ollama), driven by per-request `X-LLM-*` headers. Embeddings stay pinned to bge-m3 regardless.

**Reasoning control:** `ThinkingPolicy` — PLAN suppresses model reasoning by default (fast, clean JSON), COMPOSE thinks by default; a UI "no-think" toggle (`X-LLM-No-Think`) forces suppression everywhere and maps to `reasoning_effort` on cloud reasoning models.

Repo: `github.com/harmonova/base`

</details>

<details>
<summary><b>🎚️ harmonova-audio-analysis-service</b> — Python / FastAPI audio + ML (scoped exception)</summary>

<br>

An **approved, scoped exception** to "core takes no audio": the **only** place server-side audio bytes, DSP, or ML inference may live. Not a Maven module; the web app reaches it over HTTP only.

- **Stack:** FastAPI · librosa (DSP: bpm, key, feature summary) · torch/torchaudio · **MERT-v1-95M** (mean-pooled embedding) · optional Essentia.
- Returns a structured `AudioAnalysisResult` — never raw audio back to callers.
- **v1 scope:** MERT is embedding-only; genre/mood are a librosa heuristic tagged `heuristic-v1` (a linear probe / MTG-Jamendo head is the v2 path).
- **Determinism (reproducibility, not core's byte-exactness):** *same file + same pinned weights → same result*. Pin `transformers==4.38`, `torchaudio`; prefer CPU/fixed seeds; treat residual ML variance as expected.

Repo: `github.com/harmonova/audio-analysis`

</details>

---

## Tech stack

| Layer | Tech |
|-------|------|
| Core | Java (pure), zero external runtime deps |
| Web / MCP | Spring Boot 4.x, Spring AI 2.0.0-RC2 |
| LLM (default) | Ollama — `qwen3` (chat), `bge-m3` (embeddings) |
| LLM (BYOK) | OpenAI · Anthropic · Gemini (OpenAI-compatible) |
| Vector store | PostgreSQL + `pgvector` |
| Reranker | Infinity serving `bge-reranker-v2-m3` (self-hosted, free) |
| Audio | Python · FastAPI · librosa · torch · MERT-v1-95M |
| Observability | OpenTelemetry → Langfuse (traces) · Prometheus/Loki/Grafana |

---

## Getting started

**Prerequisites:** JDK (per `pom.xml`), Maven, Docker + Docker Compose, [Ollama](https://ollama.com) with `qwen3` and `bge-m3` pulled.

```bash
# 1. Infra (pgvector, reranker, langfuse, observability)
docker compose up -d

# 2. Build everything (aggregator build from the parent dir)
mvn clean install

# 3. Start the MCP server FIRST (port 8090) so the web app discovers tools
./run.ps1 -Module harmonova-mcp-server      # or: mvn -pl harmonova-mcp-server spring-boot:run

# 4. Start the web app (port 8080). run.ps1 loads .env into the environment.
./run.ps1

# 5. (optional) seed the RAG corpus
curl -X POST http://localhost:8080/api/v1/knowledge/reseed

# 6. (optional) audio analysis service
docker compose --profile audio up -d --build audio-analysis
```

Open the app at **http://localhost:8080** (single-page `index.html`).

**Tests:** `mvn -q -pl harmonova-core test` (integration tests set `spring.ai.mcp.client.enabled=false` so they don't require the MCP server).

---

## Configuration (`.env`)

Selected environment variables (loaded by `run.ps1`):

```dotenv
# Reranking (free local Infinity cross-encoder, on by default)
HARMONOVA_RERANK_ENABLED=true
HARMONOVA_RERANK_PROVIDER=local        # local | voyage
HARMONOVA_RERANK_MODEL=bge-reranker-v2-m3
HARMONOVA_RERANK_BASE_URL=http://localhost:8085

# Beat-production RAG
HARMONOVA_BEAT_RAG_THRESHOLD=0.5
HARMONOVA_BEAT_RAG_TOPK=4
HARMONOVA_BEAT_RAG_RERANK_SHORTLIST=20

# Ollama reasoning/output budget (reasoning models share num_predict between thinking and the answer)
HARMONOVA_OLLAMA_NUM_PREDICT=3072
HARMONOVA_OLLAMA_NUM_CTX=8192

# Audio + Langfuse (see docker-compose.yml / .env.example)
HARMONOVA_AUDIO_ENABLED=false
HARMONOVA_LANGFUSE_PROMPTS_ENABLED=true
```

---

## Repository layout

This is a **polyrepo**: each module is its own Git repository, checked out side-by-side under one parent directory (which itself is not a repo — it holds `docker-compose.yml`, `run.ps1`, `infra/`, and this README).

```
harmonova/                         (parent dir — infra + docs, not a git repo)
├── harmonova-core/                → github.com/harmonova/core
├── harmonova-mcp-server/          → github.com/harmonova/mcp-server
├── harmonova/                     → github.com/harmonova/base
├── harmonova-audio-analysis-service/ → github.com/harmonova/audio-analysis
├── docker-compose.yml
└── README.md
```
