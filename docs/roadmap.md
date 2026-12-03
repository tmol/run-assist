# RunAssist — MVP Roadmap and Test Strategy

Status: Draft v0.1 · Related: [prd.md](prd.md) · [risks.md](risks.md)

Estimates are from the original vision; they are not commitments and depend on parallel work and hardware feasibility.

## 1. Phases

### Phase 0 — Technical feasibility (3–5 developer days)

| Experiment | Validation |
|---|---|
| Simultaneous HR connections | Watch and phone both receive HR |
| Android background GPS | Reliable with locked screen |
| Bluetooth headphones | Simultaneous mic and playback |
| Local wake word | Reliable outdoors |
| LiveKit voice pipeline | Natural bidirectional conversation |
| Network interruptions | Reconnection and state recovery |
| Battery | Suitable for long events |
| Cloudflare Tunnel | API access without public ports |

**Exit goal:** simultaneous HR monitoring, GPS tracking, local race state and natural voice conversation through Bluetooth headphones during an actual outdoor run.

### Phase 1 — Historical analysis and planning (5–10 days)

Activity import, structured database, conversational analysis, dynamic reports, GPX import, collaborative plan generation. FIT/GPX import is the fallback if platform APIs delay progress.

### Phase 2 — Live monitoring (5–8 days)

GPS, BLE HR, route matching, plan comparison, nutrition scheduling, local notifications, offline state management.

### Phase 3 — Conversational assistant (5–8 days)

LiveKit Cloud, self-hosted Agents, STT, LLM tools, TTS, wake word, proactive conversations, plan adaptation.

### Phase 4 — Community validation (1–2 weeks field testing)

10–20 runners. Find real value and unnecessary complexity.

**Total:** roughly 4–6 weeks for a focused prototype, then field testing.

## 2. Architect recommendation **[SA]**

1. **Reorder: 0 → 2 → 3 → 1 → 4.** The vision says the differentiator is live voice and the biggest uncertainty is outdoor reliability. Building historical analysis first delays the riskiest learning. Run Phases 2–3 against a hand-written JSON plan; analysis and collaborative planning follow.
   *Added after the Race Coach review:* planning and analysis are already proven for one runner by that prototype, which is a second reason to build the live loop first. Use its real race plan as the hand-written plan, and its race recording (including the faulty HR stretch) as the first replay-simulator trace. What remains unproven for Phase 1 is productizing it: sandbox, data import without browser scraping, cost per session (OI-8, OI-16, OI-18).
2. **Phase 0 is under-estimated.** Eight experiments including battery and outdoor wake-word trials do not fit in 3–5 days; each battery run alone takes hours. Budget 2 weeks and add: headset-button trigger, Bluetooth mic audio quality while music plays, cold-connect voice latency on mobile network.
3. **Add a design step before Phase 2:** plan / state / event schemas and the phone ↔ agent contract ([OI-2, OI-3](risks.md#2-open-issues-sa)). Everything else builds on it.
4. **FIT/GPX import is the primary path, not the fallback** ([OI-7](risks.md#2-open-issues-sa)).
5. **Privacy minimum before Phase 4**, not before commercial launch ([OI-10](risks.md#2-open-issues-sa)).

## 3. Testing strategy

- **Race replay simulator:** replay historical GPS, HR, elapsed time and simulated subjective feedback. Accelerated playback tests a six-hour race in minutes.
- Covers: route matching, reminders, deviations, recommendations, plan modifications, connectivity recovery.
- **Outdoor tests remain essential:** wind noise, Bluetooth, GPS, wake word, battery, conversation usability.
- **Benchmarks:** voice latency; concurrent sessions at 1, 5, 10, 20.

> **[SA]** The simulator must drive the *same* engine code that ships on the phone, otherwise it tests a copy. This constrains the engine's implementation language — see [OI-6](risks.md#2-open-issues-sa).
