# RunAssist — Product Vision, MVP Scope and Technical Architecture

## 1. Clarified product vision

RunAssist is an AI-powered running assistant focused on understanding, planning and executing runs, initially for endurance, trail and ultramarathon runners. It is **not an AI running coach**: it complements professional trainers, sports watches and existing training platforms rather than replacing them or prescribing long-term training programmes.

Three core capabilities:

- **Intelligent analysis:** conversational exploration of historical running data, dynamic reports, performance comparisons and competitor analysis.
- **Collaborative run planning:** design a structured execution strategy for a specific training session or race together with the runner.
- **Real-time conversational assistance:** monitor execution against the plan, discuss progress and adapt the strategy based on objective measurements and subjective feedback.

The third capability is the strongest potential differentiator: a voice assistant accompanying the runner throughout a race, understanding the current situation and helping make decisions. The runner remains the decision-maker.

## 2. Target users and initial market

Experienced runners who already use sports watches, heart rate monitors and platforms such as Strava, Garmin Connect or TrainingPeaks. Initial segments include ultramarathon, trail, mountain and marathon runners, and performance-oriented amateurs. Long races involve complex decisions about nutrition, hydration, pacing, heart rate, elevation, fatigue and remaining distance. The objective is a working product quickly, validated with the running community rather than a commercially complete platform.

## 3. Main functional capabilities

### 3.1 Intelligent historical analysis and dynamic reporting

Unlike predefined dashboards, RunAssist generates reports dynamically in response to natural-language questions. Examples:

- How has my aerobic performance evolved over six months?
- Am I running faster at the same heart rate than last year?
- Compare uphill segments across my last ten trail runs.
- When did my performance deteriorate during previous ultras?
- Compare my last three races on this course.
- Where did I lose time compared with another competitor?
- How does my performance change after four hours?

| Category | Examples |
|---|---|
| Performance evolution | Pace, HR, endurance, efficiency |
| Historical comparisons | Months, years, races |
| Terrain analysis | Uphill, downhill, flat |
| Fatigue analysis | Pace deterioration, cardiac drift |
| Race analysis | Planned versus actual execution |
| Competitor analysis | Segment times and relative performance |
| Nutrition analysis | Recorded intake versus performance |
| Custom reporting | Dynamically generated tables and charts |

Illustrative report (synthetic data): pace at 145 bpm improves from 5:35/km in January to 5:08/km in June, a 27-second improvement. Comparisons should account for terrain, elevation and temperature.

Data sources: historical Strava and TrainingPeaks activities, FIT/GPX imports, GPS tracks, heart rate streams, elevation profiles, race results and training history. Competitor data must be public or appropriately authorized, and platform terms must permit the intended use.

**Neither Strava nor TrainingPeaks is required for real-time race monitoring.**

### 3.2 Collaborative race planning

Before a race or long training session, the runner and assistant collaboratively design an execution plan using historical performance, course, objectives, nutritional preferences and previous experiences. The result is structured, editable and stored locally on the phone.

| Component | Information |
|---|---|
| Race track | GPX route, distance, elevation |
| Performance objective | Target finishing time |
| Segment strategy | Target times and effort levels |
| Heart rate strategy | Target ranges per segment |
| Nutrition | Carbohydrates, gels, caffeine |
| Hydration | Fluid and electrolyte intake |
| Aid stations | Locations and planned stops |
| Environment | Weather and temperature assumptions |
| Contingencies | Fatigue, cramps, delays, unexpected conditions |

Illustrative race: 50 km, 1,600 m ascent, target 5:45.

| Segment | Strategy | Target elapsed |
|---|---|---|
| 0–12 km | Conservative start | 1:20 |
| 12–25 km | Controlled climbing | 2:55 |
| 25–38 km | Maintain effort | 4:30 |
| 38–50 km | Adapt to remaining energy | 5:45 |

The plan is a structured data model, not merely LLM-generated prose. Both the local monitoring engine and AI assistant can interpret and modify it.

### 3.3 Real-time conversational running assistant

The assistant continuously understands the runner's position, progress and deviations from the plan. Interaction is hands-free through Bluetooth headphones, using a local wake phrase such as **Hey RunAssist**. The assistant may proactively initiate conversations when relevant events occur.

Example:

> Runner: Hey RunAssist, how am I doing compared with the plan?
>
> Assistant: You are at kilometre 23, four minutes ahead of schedule. Your heart rate is slightly above the planned range and you have another 280 metres of climbing before the next aid station. Maintain your effort rather than accelerating.
>
> Runner: My calves are getting tight and I forgot my last gel.
>
> Assistant: Reduce your effort for the next few minutes. If comfortable, take your planned gel when safe. I will record the missed intake and check how your calves feel again in ten minutes.

The assistant maintains context including conversations, symptoms, consumed gels, plan changes and scheduled follow-ups. It should distinguish ordinary fatigue from potentially serious warning signs without diagnosing medical conditions; safety takes priority over performance.

## 4. Hardware and real-time data acquisition

The existing sports watch continues recording independently. The preferred MVP uses simultaneous ANT+ and BLE connections from the chest strap, if supported by the actual hardware. The phone uses its own GPS and Bluetooth headphones.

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

Derived metrics include position along course, remaining distance and elevation, estimated finish time and deviations from plan. No live Strava or TrainingPeaks integration is necessary. Validate simultaneous strap connections; direct watch integrations can be considered later.

## 5. Local mobile monitoring engine

**Do not continuously send GPS and heart rate measurements to an LLM for reasoning.** A deterministic engine on the phone handles continuous monitoring. AI is invoked for conversation and significant events.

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

Route matching must handle switchbacks, loops and overlapping paths using progress continuity, previous position and direction, rather than only nearest-point distance.

### 5.1 Offline operation

Essential monitoring must continue without internet: GPS, route matching, HR, plan comparison, nutrition reminders, basic progress notifications, local TTS, event recording and latest plan storage. Advanced cloud conversation may be temporarily unavailable. Synchronize state when connectivity returns. Offline operation is fundamental for mountain and ultra races.

## 6. AI assistant architecture

A tool-enabled agent accesses structured runner, race and plan data. Deterministic tools perform calculations; the LLM interprets intentions, explains results and proposes adaptations.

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

### 6.1 Adaptive race planning

Preserve original plan, actual execution, adapted plan versions, modification reasons, runner feedback and assistant recommendations. For example, after unexpected fatigue at 30 km, propose reduced effort, revised finish estimate and a later check-in. This history enables post-race analysis of decisions, not just measurements.

## 7. Voice interaction architecture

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

Providers should remain replaceable. Evaluate native speech-to-speech realtime models as an alternative to modular STT–LLM–TTS.

Local wake word detection avoids continuous cloud microphone transmission and reduces privacy, bandwidth and inference costs. Proactive events include scheduled gels, sustained HR deviations, delays, approaching aid stations and follow-up checks. Notification frequency should be configurable.

## 8. Voice latency considerations

Illustrative latency budget from end of speech to beginning of response (not measured):

| Stage | Estimated ms |
|---|---:|
| Network | 120 |
| End-of-speech detection | 300 |
| Final transcription | 100 |
| LLM first token | 350 |
| TTS first audio | 150 |
| Playback buffering | 80 |
| Total | 1,100 |

Target approximately 1–2 seconds for ordinary conversations, longer for complex tool requests. Stream STT, LLM and TTS, keep connections warm, choose nearby infrastructure and support interruption. Some stages can overlap. Benchmark on Wi-Fi and mobile networks; actual inference locations and mountain connectivity matter.

Keep active race state on the phone and in backend memory. Avoid repeated PostgreSQL queries in the critical voice path; persist asynchronously with durable local state and synchronization.

## 9. Client technology

| Platform | Proposed implementation |
|---|---|
| Android | Native Flutter application |
| Windows | Initially Flutter Web in browser |
| iOS | Later Flutter application |
| macOS | Web initially |
| Linux | Web initially |

Desktop: analysis, reports, planning and post-race evaluation. Android additionally supports live GPS, BLE, background execution, wake word and voice. Host web client on Cloudflare Pages. Validate Flutter background microphone, BLE and Bluetooth audio early; native Android code may be required.

## 10. Backend technology

| Component | Technology |
|---|---|
| Language | Python |
| REST API | FastAPI |
| ORM | SQLAlchemy |
| Database | PostgreSQL |
| Geospatial | PostGIS if needed |
| Migrations | Alembic |
| Voice framework | LiveKit Agents |
| Orchestration | Tool calling initially; LangGraph if justified |
| Analytics | Python, SQL, Pandas |
| Deployment | Docker Compose |
| Source control | GitHub |
| CI/CD | GitHub Actions |
| Registry | GitHub Container Registry |
| OS | Ubuntu 24.04 LTS |

Prefer a modular backend rather than distributed microservices. Separate API, voice workers and background analytics containers for independent lifecycle and resource management.

## 11. Hosting infrastructure

Azure, Hetzner, Supabase, Cloudflare and LiveKit were considered. Preferred initial host: a single Hetzner Cloud Linux VM with root access.

Indicative CX33-class configuration: 4 shared vCPU, 8 GB RAM, 80 GB storage, European data centre, approximately EUR 8–10/month. Verify current pricing and availability. Load-test concurrent voice sessions before committing capacity.

Host FastAPI, PostgreSQL, LiveKit Agents, analytics workers, Cloudflare Tunnel and private administration. Docker Compose is sufficient; Kubernetes is unnecessary initially. Use versioned images, health checks, migrations and rollback through GitHub Actions/GHCR.

### 11.1 PostgreSQL

Prefer self-hosted PostgreSQL over Supabase initially: low fixed costs, minimal network latency, extension control and simplicity. Tradeoffs: maintenance, recovery and shared failure domain. Implement automated encrypted off-server backups from day one, potentially Cloudflare R2, and test restoration.

## 12. LiveKit Cloud versus self-hosting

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

Initially self-hosting everything on one VM appeared attractive. Security changed the preference: **LiveKit Cloud for media transport, self-hosted LiveKit Agents on Hetzner.** Retain ownership of prompts, tools, data and business logic. Cloudflare Realtime remains an alternative, but LiveKit has an integrated open-source agent ecosystem. Avoid cloud-exclusive features where portability matters.

## 13. Infrastructure security

A public IP does not require public service ports. The Hetzner VM can have outbound internet connectivity while denying unsolicited inbound traffic.

### 13.1 Cloudflare Tunnel

`cloudflared` establishes an outbound encrypted connection to Cloudflare. Public API requests pass through the edge and tunnel without exposing FastAPI directly. Apply DDoS protection, WAF and rate limiting subject to plan capabilities. The API still requires authentication and authorization.

### 13.2 Private administration

Tailscale provides a private WireGuard-based network for SSH, VS Code Remote SSH and database administration. Cloudflare Zero Trust is an alternative. Verify private SSH and recovery console access before closing public SSH.

### 13.3 Firewall

| Port | Service | Public access on Hetzner |
|---|---|---|
| 22 | SSH | Blocked |
| 80 | HTTP | Blocked |
| 443 | HTTPS | Blocked |
| 8000 | FastAPI | Blocked |
| 5432 | PostgreSQL | Blocked |
| 6379 | Redis if required | Blocked |
| 7880 | LiveKit signaling | Blocked |
| 7881 | WebRTC TCP | Blocked |
| 7882 | WebRTC UDP | Blocked |
| 3478 | TURN | Blocked |

Deny unsolicited inbound IPv4 and IPv6 traffic using Hetzner Cloud Firewall. Allow necessary outbound traffic and stateful return traffic. Do not publish internal Docker service ports; Docker-published ports may bypass conventional UFW rules.

### 13.4 WebRTC risk

WebRTC encrypts media, but exposed media ports remain susceptible to UDP floods, connection exhaustion, malformed packets, software vulnerabilities and TURN abuse if misconfigured. On a shared VM, resource exhaustion can affect API and database availability. Managed media removes direct media exposure from the core server, not all application risks. If self-hosting later, consider a separate media VM.

### 13.5 Additional controls

| Area | Measure |
|---|---|
| Authentication | OAuth2 / OIDC |
| Authorization | Validate every protected endpoint |
| API protection | WAF, IP and user rate limits, request size limits |
| AI consumption | Per-user quotas |
| Voice access | Short-lived room-scoped JWTs |
| Sessions | Configurable per-user concurrency limits |
| SSH | Keys only; disable passwords and direct root login |
| Database | Private Docker network |
| Containers | Non-root where supported; resource limits |
| OS | Automatic security updates |
| Secrets | Protected deployment credentials |
| Backups | Encrypted off-server copies |
| Accounts | MFA |
| Monitoring | Application and infrastructure alerts |

Health measurements, GPS tracks and voice data raise GDPR and privacy considerations. Investigate provider retention, international transfers, EU residency, consent and data minimization before commercial launch.

## 14. Consolidated architecture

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

Low fixed costs, small public attack surface, ownership of core application and straightforward scaling.

## 15. Estimated operational costs

| Fixed component | Monthly estimate |
|---|---:|
| Hetzner VM | EUR 8–10 |
| Cloudflare Pages, Tunnel, DNS | Free tiers initially |
| Cloudflare R2 | Within free allowance |
| PostgreSQL, Docker Compose, LiveKit Agents | No software subscription |
| LiveKit Cloud | Within free allowance initially |
| Tailscale | Free if eligible |
| GitHub Actions | Within free allowance |
| Total initial fixed infrastructure | Approximately EUR 10 |

Variable costs: STT, TTS, LLM and eventually media transport. Distinguish total race duration, connected participant minutes and actual conversation minutes. A six-hour race may involve only 10–20 minutes of active conversation. Avoid unnecessary continuous cloud speech processing.

Illustrative cost model: 20 runners × 4 runs/month × 15 conversation minutes = 1,200 minutes. At an assumed combined AI cost of EUR 0.04/min, AI costs EUR 48 and total approximately EUR 58/month before other charges. This is a scenario, not provider pricing. Excludes paid media transport, historical analysis, taxes, domain and other charges. Connected participant minutes may substantially exceed conversation minutes. A roughly USD 50/month LiveKit subscription may still be worthwhile for security and operational simplicity. Verify actual prices and commercial free-tier eligibility.

## 16. MVP implementation strategy

### Phase 0 — Technical feasibility (3–5 developer days)

| Experiment | Validation |
|---|---|
| Simultaneous HR connections | Watch and phone receive HR |
| Android background GPS | Reliable locked-screen operation |
| Bluetooth headphones | Simultaneous mic and playback |
| Local wake word | Reliable outdoors |
| LiveKit voice pipeline | Natural bidirectional conversation |
| Network interruptions | Reconnection and state recovery |
| Battery | Suitability for long events |
| Cloudflare Tunnel | API access without public ports |

### Phase 1 — Historical analysis and planning (5–10 developer days)

Basic activity import, structured database, conversational analysis, dynamic reports, GPX import and collaborative plan generation. FIT/GPX imports are a fallback if platform APIs delay progress.

### Phase 2 — Live monitoring (5–8 developer days)

GPS, BLE HR, route matching, plan comparison, nutrition scheduling, local notifications and offline state management.

### Phase 3 — Conversational assistant (5–8 developer days)

LiveKit Cloud, self-hosted Agents, STT, LLM tools, TTS, wake word, proactive conversations and plan adaptation.

### Phase 4 — Community validation (1–2 weeks initial field testing)

Introduce to 10–20 runners. Discover meaningful value and unnecessary complexity. A focused prototype may take roughly 4–6 weeks followed by field testing; estimates are not commitments and depend on parallel work and hardware feasibility.

## 17. Testing strategy

Build a historical race replay simulator to replay GPS, HR, elapsed time and simulated subjective feedback. Accelerated playback allows a six-hour race to be tested in minutes. Test route matching, reminders, deviations, recommendations, plan modifications and connectivity recovery. Actual outdoor tests remain essential for wind noise, Bluetooth, GPS, wake word, battery and conversation usability. Benchmark voice latency and concurrent sessions (e.g. 1, 5, 10, 20).

## 18. Main technical and product risks

| Risk | Impact | Mitigation |
|---|---|---|
| Android background restrictions | High | Early native feasibility tests |
| Poor connectivity | High | Offline monitoring |
| Wind and breathing noise | High | Outdoor STT testing |
| Battery | High | Local wake word, efficient GPS |
| HR strap compatibility | Medium–high | Test ANT+ and BLE |
| Route matching errors | High | Continuity-aware algorithm |
| Incorrect AI recommendations | High | Deterministic calculations, safety rules |
| Excessive notifications | Medium | Configurable frequency |
| AI latency | Medium | Streaming, warm connections |
| AI costs | Medium | Event-driven processing, quotas |
| External API restrictions | Medium–high | FIT/GPX fallback |
| Single VM failure | Medium–high | Offline mobile, backups |
| Privacy and GDPR | High | Data minimization, provider assessment |

The biggest uncertainty is whether the entire experience works reliably and naturally while running outdoors for hours, not whether the backend can be implemented.

## 19. Future scaling

1. POC: one Hetzner VM, PostgreSQL, FastAPI, analytics workers, LiveKit Agents and managed media.
2. Early commercial: larger VM or separate workers, improved monitoring and backups, managed DB if justified.
3. Growth: horizontally scaled API and agent workers, independent database, job queues and regional deployments.

Self-hosted LiveKit remains an option if media costs justify the security and operational responsibility. Scale based on actual demand.

## 20. Product validation criteria

| Area | Question |
|---|---|
| Historical analysis | Insights not easily available elsewhere? |
| Dynamic reporting | More useful than predefined dashboards? |
| Planning | Better execution strategies? |
| Live assistance | Improved decision-making during races? |
| Nutrition | Better adherence to intake plan? |
| Adaptation | Meaningful responses to unexpected situations? |
| Voice | Natural while running? |
| Reliability | Trustworthy during long races? |
| Distraction | Helpful without intrusion? |
| Retention | Voluntary repeated use? |
| Commercial potential | Willingness to pay? |

Strongest signal: runners voluntarily use RunAssist repeatedly during important training sessions and races.

## 21. Consolidated decisions

| Topic | Current preference |
|---|---|
| Positioning | Running assistant, not coach |
| Audience | Trail, ultra, endurance |
| Innovation | Dynamic analysis, planning, live conversation |
| Platforms | Android and Windows Web |
| Client | Flutter |
| Backend | Python / FastAPI |
| DB | Self-hosted PostgreSQL |
| Live HR | BLE chest strap |
| Position | Phone GPS |
| Track | Local GPX |
| Monitoring | Local deterministic engine |
| AI | Tool-enabled cloud LLM |
| Media | LiveKit Cloud |
| Voice agent | Self-hosted LiveKit Agents |
| STT / TTS | Deepgram / ElevenLabs candidates |
| Wake word | Local detection |
| Offline | Mandatory for essential monitoring |
| Hosting | Hetzner Cloud |
| Deployment | Docker Compose |
| Web hosting | Cloudflare Pages |
| API connectivity | Cloudflare Tunnel |
| Administration | Tailscale |
| Public inbound VM ports | None required |
| CI/CD | GitHub Actions |
| Backups | Cloudflare R2 candidate |
| Initial fixed costs | Approximately EUR 10/month |
| Validation group | 10–20 runners |

These are proposed decisions, not irreversible commitments. Provider pricing, API permissions, wake word licensing, Flutter background capabilities, hardware compatibility, latency and concurrent capacity require validation.

## 22. Conclusion

RunAssist connects historical understanding, race preparation and real-time execution. Sports watches measure what is happening; training platforms store and analyze what happened; coaches prepare athletes for future performance. RunAssist helps athletes manage **what is happening right now, in the context of what was planned and what happened previously**.

The combination of objective measurements and subjective feedback is central: course, effort plan, heart rate, position, nutrition and history combined with how the runner actually feels.

Guiding principles:

- Keep continuous monitoring local and deterministic.
- Use AI for contextual reasoning and natural communication.
- Preserve existing hardware and training ecosystems.
- Ensure essential functionality offline.
- Self-host core intellectual property and business logic.
- Outsource difficult commodity infrastructure where justified.
- Minimize publicly exposed infrastructure.
- Validate actual value before expanding.

**Immediate next step:** demonstrate simultaneous HR monitoring, GPS tracking, local race state and natural voice conversation through Bluetooth headphones during an actual outdoor run. If reliable, this establishes the foundation for the most distinctive capability of RunAssist.
