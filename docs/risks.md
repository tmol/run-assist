# RunAssist — Risks and Open Issues

Status: Draft v0.1 · Related: [sad.md](sad.md) · [roadmap.md](roadmap.md) · [decisions.md](decisions.md)

## 1. Risk register (from vision)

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

The biggest uncertainty is whether the whole experience works reliably and naturally while running outdoors for hours — not whether the backend can be built.

## 2. Open issues **[SA]**

From the architecture review of 2026-12-03. Each needs a decision; proposals are starting points, not settled.

| ID | Issue | Why it matters | Proposal |
|---|---|---|---|
| OI-1 | **Differentiator is cloud-only; target races are offline.** Conversation needs LiveKit + STT + LLM + TTS. Mountain ultras often have no coverage. | The wake word fires and nothing answers — exactly where the product is supposed to shine. | Define tiers: T0 offline alerts (local TTS) · T1 offline voice commands with on-device STT and fixed intents (status, log gel, log feeling) · T2 cloud conversation. Decide whether T1 is MVP. |
| OI-2 | **Race-state ownership and tool execution are undefined.** Live state is on the phone; the agent runs on the VM. "State on the phone and in backend memory" is two copies with no sync rule. | Core correctness. `record_nutrition` and `update_race_plan` mutate state that the offline engine also mutates. | Phone is authoritative. Append-only event log on phone. Snapshot pushed to the agent at session start; mutating tools execute on the phone via LiveKit RPC; backend holds a replica. |
| OI-3 | **No data model.** Plan, race state and event log have no schema. | It is the contract between planner, engine, agent and replay simulator. | Versioned JSON schemas as the first design artefact. Derive them from the prototype's real plan: per-section guidance type (range / cap / floor / by feel), checkpoints with a decision point, gels with brand and water source, stops, sodium. Include the runner profile. |
| OI-4 | **Voice session lifecycle undecided.** Always connected vs connect on wake. | Drives cost (connected minutes), battery, and first-response latency. The 1.1 s budget assumes a warm connection. | Connect on wake, local earcon while connecting, disconnect after idle timeout. Measure cold-start latency in Phase 0. |
| OI-5 | **Bluetooth audio constraints not addressed.** A headset mic uses the HFP profile: narrowband audio, and music playback degrades or pauses while it is open. Continuous wake-word listening over the headset keeps that link open for hours. | Runner loses music quality and headset battery; STT accuracy drops on narrowband plus wind. | Add headset-button push-to-talk as a trigger (possibly the primary one). Test wake word over headset mic vs phone mic in Phase 0. |
| OI-6 | **Engine language and Flutter boundary.** Background GPS, BLE and microphone need a native Android foreground service; Dart background execution is fragile. Recent Android versions also restrict starting microphone capture from the background. | Decides how much is native, iOS reuse, and whether the replay simulator runs the real engine. | Engine as one headless-runnable module (Kotlin, or Dart if Phase 0 proves it stable); Flutter for UI. Race session started from the UI before the start line. |
| OI-7 | **Data source access is weaker than assumed.** Strava API terms (2024 update) restrict AI use of API data and showing one user's data to others; multi-user apps need approval. TrainingPeaks API is partner-gated. | Historical import and competitor analysis may not be permitted via these APIs. | FIT/GPX import as primary path. Competitor analysis limited to public race results, or post-MVP. Verify current terms before building any connector. |
| OI-8 | **Workshop agent needs code execution.** *Revised after the Race Coach review:* the prototype's value came from the agent writing new analysis per question. A curated metric library (my first proposal) would remove it. | Generated code must be sandboxed with per-user read-only data scope. Wrong numbers presented confidently — the prototype retracted findings after a sensor fault. | Sandboxed code-executing agent from the start. Mandatory data-quality check and stated limits in every analysis (PRD A-6, A-7). Choose sandbox and agent framework by spike. |
| OI-9 | **No identity provider.** OAuth2 / OIDC named, nothing chosen. | Self-hosting one on an 8 GB VM is real weight and attack surface. | Managed IdP or social login for MVP. |
| OI-10 | **Privacy deferred too late.** HR, GPS and voice go to third-party processors. | Applies from the first external tester (Phase 4), not from commercial launch. | Consent, per-provider DPA and retention settings, deletion path before Phase 4. |
| OI-11 | **Safety behaviour unspecified.** "Distinguish fatigue from serious warning signs." | Liability and real harm if an LLM improvises here. | Deterministic red-flag rules, scripted responses, clear disclaimer. LLM never overrides them. |
| OI-12 | **NFRs not measurable.** No battery, duration, accuracy or percentile targets. | Phase 0 has no pass / fail line. | See proposed targets in [prd.md § 6](prd.md#6-non-functional-requirements). |
| OI-13 | **Scope and sequencing.** Three products in one (analytics, planner, live voice); riskiest part built last; Phase 0 under-estimated. | Late discovery of the make-or-break risk. | See [roadmap.md § 2](roadmap.md#2-architect-recommendation-sa). |
| OI-14 | **Android-only live mode.** | Shrinks the 10–20 runner test pool. | Accept for MVP; ask testers' platform early. |
| OI-15 | **Report-page architecture undefined.** *Revised after the Race Coach review:* a fixed chart-definition schema (my first proposal) cannot express charts like "minutes behind a rival by km". The prototype generated a whole HTML page with bespoke charts ([prd.md § 4.4](prd.md#44-customisation)). | Agent-generated HTML shown inside the app is untrusted content next to health data. Flutter's own charting is bypassed; consistency and offline viewing of pages are open. | Agent generates self-contained HTML report pages; client shows them in an isolated webview with no access to app credentials. Store versions per race. A shared style and chart helper library keeps pages consistent. |
| OI-16 | **Workshop-agent cost not modelled.** Cost model covers voice minutes only. | Likely the dominant variable cost; decides pricing and quotas. | Measure tokens for one full race cycle (plan, review, training analysis) in a spike; add per-user budget. |
| OI-17 | **Live HR monitor has no fault filtering.** In the prototype's race a chest strap gave false highs and impossible drops for about 14 km in cold, dry air. | The engine would raise false "HR above plan" alerts, and the runner follows HR guidance literally. | Plausibility filter before any HR event (rate-of-change limits, cadence cross-check); suppress alerts and say so when the signal is unreliable. Include such a trace in the replay simulator. |
| OI-18 | **Prototype data access cannot ship.** History and the rival's activity were read from the runner's own signed-in Strava and TrainingPeaks pages in a browser. | A product cannot do this; it is the only path proven so far. Extends OI-7. | FIT / GPX upload first. Planned-vs-done training (TrainingPeaks) needs an import path or manual entry. Competitor comparison stays out of MVP. |

**Blocking for design:** OI-1, OI-2, OI-3, OI-4. **Blocking for Phase 0 plan:** OI-5, OI-6, OI-12.
