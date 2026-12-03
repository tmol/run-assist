# RunAssist — Solution Architecture (SAD)

Status: Draft v0.1 · Related: [prd.md](prd.md) · [security.md](security.md) · [decisions.md](decisions.md) · [risks.md](risks.md)

## 1. Architecture principles

1. Keep continuous monitoring local and deterministic.
2. Use AI for contextual reasoning and natural communication.
3. Preserve existing hardware and training ecosystems.
4. Essential functionality works offline.
5. Self-host core IP and business logic.
6. Outsource difficult commodity infrastructure where justified.
7. Minimize publicly exposed infrastructure.
8. Validate actual value before expanding.

## 2. System overview

```mermaid
flowchart TD
  Web[Windows / Flutter Web] --> CF[Cloudflare Pages / DNS / WAF]
  Android[Android / Flutter / GPS / BLE] --> CF
  Android <-->|WebRTC| LK[LiveKit Cloud / TURN]
  subgraph VM[Hetzner Ubuntu VM - Docker Compose - no public inbound service ports]
    Tunnel[cloudflared]
    API[FastAPI / tools]
    Agent[LiveKit Agents]
    Worker[Analytics workers]
    DB[(PostgreSQL)]
    TS[Tailscale administration]
    Tunnel --> API
    API --> DB
    Agent --> API
    Worker --> DB
  end
  Tunnel -->|Outbound tunnel| CF
  Agent <-->|Outbound-initiated connection| LK
  Agent --> STT[Deepgram]
  Agent --> LLM[Cloud LLM]
  Agent --> TTS[ElevenLabs]
  Worker --> History[Strava / TrainingPeaks]
  DB --> Backup[Cloudflare R2 backups]
  Admin[Developer workstation] <-->|Private network| TS
```

Outcome: low fixed costs, small public attack surface, ownership of the core application, straightforward scaling.

## 3. Live data acquisition

The sports watch keeps recording independently. Preferred MVP: chest strap connected simultaneously over ANT+ (watch) and BLE (phone), if the hardware supports it. Phone uses its own GPS and Bluetooth headphones.

```mermaid
flowchart TD
  HR[Chest HR strap] -->|ANT+| Watch[Sports watch]
  HR -->|BLE| Phone[Android phone / RunAssist]
  GPS[Phone GPS] --> Phone
  Watch --> Ecosystem[Garmin / Strava / TrainingPeaks]
  Phone <-->|Voice| Headphones[Bluetooth headphones]
```

| Live data | Source |
|---|---|
| Race track | Local GPX |
| Execution plan | Local structured data |
| Position | Phone GPS |
| Heart rate | Chest strap via BLE |
| Elapsed time | Phone |
| Nutrition consumed | Runner voice feedback |
| Subjective condition | Runner voice feedback |

Derived: position along course, remaining distance and elevation, estimated finish, deviations from plan. No live Strava / TrainingPeaks integration needed. Direct watch integration is a later option.

## 4. Local monitoring engine (phone)

**GPS and HR are never streamed continuously to an LLM.** A deterministic on-phone engine handles continuous monitoring; AI is invoked only for conversation and significant events.

```mermaid
flowchart TD
  GPS[GPS] --> Engine[Local deterministic engine]
  HR[Heart rate] --> Engine
  Plan[Race plan] --> Engine
  Engine --> Local[Offline notifications and TTS]
  Engine --> AI[Cloud AI assistant: contextual reasoning]
```

| Component | Responsibility |
|---|---|
| Route matcher | Match GPS to planned track |
| Progress calculator | Completed and remaining distance |
| Elevation calculator | Remaining ascent and descent |
| HR monitor | Sustained deviations from planned effort |
| Nutrition scheduler | Planned and reported intake |
| Time estimator | Finish and segment arrival estimates |
| Event detector | Identify situations requiring attention |
| Local state manager | Maintain race state and events |
| Notification engine | Offline voice reminders |

Route matching must handle switchbacks, loops and overlapping paths using progress continuity, previous position and direction — not nearest-point distance alone.

### 4.1 Offline operation

Works without internet: GPS, route matching, HR, plan comparison, nutrition reminders, basic progress notifications, local TTS, event recording, latest plan storage. Cloud conversation may be temporarily unavailable. State synchronizes when connectivity returns. This is fundamental for mountain and ultra races.

> **[SA]** The differentiating feature (conversation) is the part that does not work offline. Capability tiers and state ownership are undefined — see [OI-1, OI-2, OI-3](risks.md#2-open-issues-sa).

## 5. AI assistant

### 5.0 Two agents, not one **[SA]**

Planning and analysis ([prd.md § 4.1, 4.3, 4.4](prd.md#4-capabilities)) need a different kind of agent from the live assistant.

| | Workshop agent (planning, analysis) | Live agent (race) |
|---|---|---|
| Interaction | Text, minutes per answer acceptable | Voice, ~1–2 s |
| Capability | Writes and runs analysis code; generates report pages and charts | Calls a fixed set of deterministic tools |
| Why | Open-ended questions fit no predefined metric or chart (PRD C-1) | Latency, safety, predictability |
| Runs | Backend, sandboxed code execution, per-user data scope | LiveKit Agents worker + phone engine |
| Output | Report page (HTML), runner-profile updates, **structured plan JSON** | Spoken answers, plan changes, event log |
| Cost driver | LLM tokens per session — heavy | Voice minutes |

The structured plan and the runner profile are the hand-over between the two. The workshop agent must emit a plan the engine can execute, validated against the plan schema (OI-3), alongside the page the runner reads.

Not designed: sandbox technology, agent framework for the workshop agent, where report pages are stored and served, how the client embeds them (webview). See [OI-8, OI-15, OI-16](risks.md#2-open-issues-sa).

### 5.1 Live agent

Tool-enabled agent over structured runner, race and plan data. Deterministic tools calculate; the LLM interprets intent, explains results and proposes adaptations.

| Tool | Purpose |
|---|---|
| `get_race_status` | Current position, time, pace, HR |
| `get_race_plan` | Current execution plan |
| `get_remaining_route` | Remaining distance and elevation |
| `get_nutrition_status` | Planned and actual nutrition |
| `record_nutrition` | Record gels, drinks and intake |
| `record_runner_feedback` | Record subjective condition |
| `estimate_finish_time` | Calculate finish estimate |
| `update_race_plan` | Apply agreed strategy changes |
| `schedule_checkin` | Schedule future conversation |
| `query_historical_runs` | Retrieve historical data |
| `compare_activities` | Compare selected runs |
| `generate_report` | Generate analytical reports |

**Adaptive planning:** preserve original plan, actual execution, adapted plan versions, modification reasons, runner feedback and assistant recommendations. Example: after unexpected fatigue at 30 km, propose reduced effort, a revised finish estimate and a later check-in.

**State in the voice path:** keep active race state on the phone and in backend memory. No repeated PostgreSQL queries in the critical voice path; persist asynchronously with durable local state and synchronization.

## 6. Voice pipeline

```mermaid
flowchart TD
  Runner[Runner / Bluetooth microphone] --> LK[LiveKit Cloud WebRTC]
  LK --> Agent[Self-hosted LiveKit Agents]
  Agent --> STT[Deepgram STT]
  STT --> LLM[Cloud LLM and application tools]
  LLM --> TTS[ElevenLabs TTS]
  TTS --> Agent
  Agent --> LK
  LK --> Audio[Runner hears response]
```

| Component | Initial candidate |
|---|---|
| Audio streaming | LiveKit Cloud |
| Agent framework | Open-source LiveKit Agents |
| Speech recognition | Deepgram Nova |
| LLM | Fast tool-capable cloud model |
| Speech synthesis | ElevenLabs Flash |
| Wake word | Picovoice Porcupine or alternative |
| Offline notifications | Native Android TTS |
| Audio encoding | WebRTC / Opus |

- Providers stay replaceable. Evaluate native speech-to-speech realtime models as an alternative to modular STT–LLM–TTS.
- Local wake word avoids continuous cloud microphone transmission (privacy, bandwidth, inference cost).

### 6.1 Latency budget (illustrative, not measured)

End of speech → start of response:

| Stage | Estimated ms |
|---|---:|
| Network | 120 |
| End-of-speech detection | 300 |
| Final transcription | 100 |
| LLM first token | 350 |
| TTS first audio | 150 |
| Playback buffering | 80 |
| **Total** | **1,100** |

Target ~1–2 s for ordinary conversation. Stream STT, LLM and TTS; keep connections warm; choose nearby infrastructure; support interruption. Benchmark on Wi-Fi and mobile networks — inference location and mountain connectivity matter.

### 6.2 LiveKit: Cloud vs self-hosted

| Characteristic | Self-hosted LiveKit | LiveKit Cloud |
|---|---|---|
| Media cost | Infrastructure | Free allowance, then paid usage |
| Voice agent ownership | Self-hosted | Self-hosted |
| Public WebRTC ports on Hetzner | Required | Not required |
| TURN | Self-managed | Managed |
| Media server patching | Self-managed | Managed |
| Global routing | Limited | Managed |
| DDoS exposure | Direct server exposure | Media infrastructure outsourced |
| Operational complexity | Higher | Lower |
| Migration flexibility | High | High for common features |

**Choice: LiveKit Cloud for media transport, self-hosted LiveKit Agents on Hetzner.** Security drove this. Prompts, tools, data and business logic stay owned. Avoid cloud-exclusive features where portability matters. Cloudflare Realtime is an alternative without the integrated open-source agent ecosystem.

## 7. Client technology

| Platform | Implementation |
|---|---|
| Android | Native Flutter application |
| Windows | Flutter Web in browser initially |
| iOS | Flutter application, later |
| macOS / Linux | Web initially |

Desktop: analysis, reports, planning, post-race evaluation. Android adds live GPS, BLE, background execution, wake word and voice. Web client hosted on Cloudflare Pages. Validate Flutter background microphone, BLE and Bluetooth audio early; native Android code may be required.

## 8. Backend technology

| Component | Technology |
|---|---|
| Language | Python |
| REST API | FastAPI |
| ORM | SQLAlchemy |
| Database | PostgreSQL (PostGIS if needed) |
| Migrations | Alembic |
| Voice framework | LiveKit Agents |
| Orchestration | Tool calling initially; LangGraph if justified |
| Analytics | Python, SQL, Pandas |
| Deployment | Docker Compose |
| Source control / CI/CD / registry | GitHub / GitHub Actions / GHCR |
| OS | Ubuntu 24.04 LTS |

Modular backend, not microservices. Separate containers for API, voice workers and background analytics (independent lifecycle and resource limits).

## 9. Hosting

Considered: Azure, Hetzner, Supabase, Cloudflare, LiveKit. **Preferred: one Hetzner Cloud Linux VM with root access.**

- Indicative CX33-class: 4 shared vCPU, 8 GB RAM, 80 GB storage, EU data centre, ~EUR 8–10/month. Verify current pricing.
- Hosts FastAPI, PostgreSQL, LiveKit Agents, analytics workers, Cloudflare Tunnel, private administration.
- Docker Compose is sufficient; no Kubernetes. Versioned images, health checks, migrations and rollback through GitHub Actions / GHCR.
- Load-test concurrent voice sessions before committing capacity.

**PostgreSQL:** self-hosted rather than Supabase — low fixed cost, minimal latency, extension control, simplicity. Tradeoffs: maintenance, recovery, shared failure domain. Automated encrypted off-server backups from day one (Cloudflare R2 candidate); test restoration.

## 10. Cost model

| Fixed component | Monthly estimate |
|---|---:|
| Hetzner VM | EUR 8–10 |
| Cloudflare Pages, Tunnel, DNS | Free tiers initially |
| Cloudflare R2 | Within free allowance |
| PostgreSQL, Docker Compose, LiveKit Agents | No software subscription |
| LiveKit Cloud | Within free allowance initially |
| Tailscale | Free if eligible |
| GitHub Actions | Within free allowance |
| **Total fixed** | **~EUR 10** |

Variable: STT, TTS, LLM, eventually media transport. Distinguish **race duration**, **connected participant minutes** and **actual conversation minutes** — a six-hour race may involve only 10–20 minutes of conversation.

Illustrative scenario (not provider pricing): 20 runners × 4 runs/month × 15 conversation minutes = 1,200 min. At an assumed EUR 0.04/min combined AI cost → EUR 48 AI, ~EUR 58/month total, excluding paid media transport, historical analysis, taxes and domain. A ~USD 50/month LiveKit subscription may still be worthwhile for security and operational simplicity. Verify actual prices and commercial free-tier eligibility.

> **[SA]** Connected minutes depend on the unresolved session-lifecycle decision — see [OI-4](risks.md#2-open-issues-sa).

> **[SA]** This model counts voice only. Planning and analysis sessions are long, code-writing agent conversations (the prototype ran to roughly 900 messages for one race) and are likely the larger variable cost. Not estimated — see [OI-16](risks.md#2-open-issues-sa).

## 11. Scaling path

1. **POC:** one Hetzner VM — PostgreSQL, FastAPI, analytics workers, LiveKit Agents, managed media.
2. **Early commercial:** larger VM or separate workers, better monitoring and backups, managed DB if justified.
3. **Growth:** horizontally scaled API and agent workers, independent database, job queues, regional deployments.

Self-hosted LiveKit remains an option if media costs justify the security and operational burden (use a separate media VM). Scale on actual demand.

## 12. Not yet designed **[SA]**

The vision describes components but not the contracts between them. Missing before implementation:

- Plan / race-state / event-log data model (schemas, versioning).
- Phone ↔ backend sync protocol and conflict rules.
- Where each agent tool executes (phone vs backend).
- Voice session lifecycle (connect on wake vs always connected).
- Identity provider and auth flow.
- Workshop agent: sandboxed code execution, framework, per-user data scope (OI-8).
- Report pages: generation, storage, serving, embedding in the client (OI-15).
- Runner profile: storage format, who writes it, how the live agent reads it.
- Sensor-fault filtering in the HR monitor (OI-17).

Tracked in [risks.md § Open issues](risks.md#2-open-issues-sa).
