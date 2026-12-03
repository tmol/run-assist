# RunAssist — Product Requirements (PRD)

Status: Draft v0.2 · Related: [sad.md](sad.md) · [roadmap.md](roadmap.md) · [risks.md](risks.md)

## 1. Vision

RunAssist is an AI-powered running assistant for endurance, trail and ultramarathon runners.

> Watches measure what is happening. Training platforms analyse what happened. Coaches prepare future performance. RunAssist helps athletes to:
>
> - **Plan** races using heavily customizable visualisations — nutrition, HR, pace, etc.
> - **Manage and adapt** the race interactively in real time.
> - **Analyse** races in detail using heavily customizable visualisations.

It combines objective measurements (course, heart rate, position, nutrition, history) with subjective feedback (how the runner feels). The runner remains the decision-maker.

## 2. Non-goals

- **Not a coach.** No long-term training programmes; complements trainers, watches and training platforms.
- **Not a medical tool.** No diagnosis. Safety takes priority over performance.
- **Not a watch replacement.** The watch keeps recording independently.

## 3. Target users

Experienced runners who already use a sports watch, a heart rate monitor and platforms such as Strava, Garmin Connect or TrainingPeaks: ultra, trail, mountain and marathon runners; performance-oriented amateurs.

Their problem: long races require many decisions about pacing, heart rate, nutrition, hydration, elevation and fatigue.

## 4. Capabilities

### 4.1 Plan

Runner and assistant build the race plan together in conversation.

| ID | Requirement | MVP |
|---|---|---|
| P-1 | Plan chart: course profile with sections, HR guidance, water / food points and every gel placed on it | Yes |
| P-2 | Guidance per section is one of: HR range, cap, floor, or "by feel" | Yes |
| P-3 | Checkpoints in race clock and time of day, with a late decision point | Yes |
| P-4 | Fueling from the gels the runner owns: carbs, caffeine, time, km and water source for each; carry list; totals per hour | Yes |
| P-5 | Stops: which stations, standing time, what to do; sodium and fluid schedule | Yes |
| P-6 | Readiness check: recent training compared with the build before earlier races; target adjusted to it | Yes |
| P-7 | Logistics: mandatory-kit checklist, morning timeline, open items (weather, trail state) | Yes |
| P-8 | Uses past editions of the same race and the runner profile (§ 4.5) | Yes |
| P-9 | Compare two plan scenarios (e.g. 5:45 vs 6:00 target) | Later |

The plan exists in two forms that must agree: the **report page** the runner reads and the **structured plan** the phone executes during the race.

### 4.2 Manage and adapt (live)

A voice assistant accompanies the runner during the race.

| ID | Requirement | MVP |
|---|---|---|
| L-1 | Tracks position, progress, HR and nutrition against the plan | Yes |
| L-2 | Hands-free through Bluetooth headphones, triggered by wake phrase | Yes |
| L-3 | Answers questions: "how am I doing compared with the plan?" | Yes |
| L-4 | Speaks first on relevant events: gel due, sustained HR deviation, delay, aid station ahead, follow-up check | Yes |
| L-5 | Records what the runner reports: gels taken, symptoms, how it feels | Yes |
| L-6 | Adapts the plan together with the runner; keeps original plan, changes and reasons | Yes |
| L-7 | Essential monitoring and reminders work without internet | Yes |
| L-8 | Notification frequency is configurable | Yes |
| L-9 | Voice only: no screen interaction needed while running | Yes |

Example:

> **Runner:** Hey RunAssist, how am I doing compared with the plan?
>
> **Assistant:** You are at kilometre 23, four minutes ahead of schedule. Your heart rate is slightly above the planned range and you have another 280 metres of climbing before the next aid station. Maintain your effort rather than accelerating.
>
> **Runner:** My calves are getting tight and I forgot my last gel.
>
> **Assistant:** Reduce your effort for the next few minutes. Take your planned gel when safe. I will record the missed intake and check on your calves in ten minutes.

### 4.3 Analyse

The runner asks questions in natural language; the assistant produces the analysis and the charts.

| ID | Requirement | MVP |
|---|---|---|
| A-1 | Post-race review: plan vs actual, section by section; what went well, what cost time, points for next time | Yes |
| A-2 | Asks the runner what data cannot show: weather, trail state, gels actually taken, stomach, how it felt | Yes |
| A-3 | Same race across years: splits, HR, stopped time, conditions side by side | Yes |
| A-4 | Training-build check: weeks before each race compared (km, climb, long runs, session types, planned vs done) against the result | Yes |
| A-5 | Performance over time: pace at the same HR, terrain (uphill / downhill / flat), fatigue (pace fade, cardiac drift) | Yes |
| A-6 | Data-quality check before conclusions: detect sensor faults, flag them, exclude affected data | Yes |
| A-7 | Findings as narrative next to charts, with stated limits and strength of evidence | Yes |
| A-8 | Competitor comparison: gap by km over the course profile, where the data is permitted | Later |

Example questions:

- Am I running faster at the same heart rate than last year?
- Compare my last three races on this course.
- When did my performance deteriorate during previous ultras?
- How did my training before this race differ from last year's?

Data sources: FIT / GPX imports; Strava and TrainingPeaks where their terms permit.

### 4.4 Customisation

What "heavily customizable" means for planning and analysis:

| ID | Requirement | MVP |
|---|---|---|
| C-1 | Open-ended: any question can produce a new analysis and a new chart. No fixed chart catalogue | Yes |
| C-2 | Changed by conversation: "add a tab for this", "show it by km" | Yes |
| C-3 | One living report page per race, with tabs (plan, fueling, past races, comparisons, training, kit) that grow on request | Yes |
| C-4 | Readable on the phone, shareable by link | Yes |
| C-5 | Interactive: hover / tap for values, checklists that tick | Yes |
| C-6 | Corrections propagate: fixing a fact updates every page that used it | Yes |
| C-7 | Direct UI controls for common changes (toggle a series, switch axis) | Later |

### 4.5 Runner profile

A persistent record of what the assistant has learned about the runner, used by planning, live assistance and analysis.

| ID | Requirement | MVP |
|---|---|---|
| R-1 | Habits and preferences: fueling habits, gels that work late in a race, runs or hikes climbs | Yes |
| R-2 | Lessons from each race, with the evidence behind them | Yes |
| R-3 | Physiology with source and confidence: e.g. threshold HR from a dated test | Yes |
| R-4 | Readable and editable by the runner; nothing is learned silently | Yes |

## 5. MVP scope

| In | Later |
|---|---|
| Android app: live GPS, BLE heart rate, background operation, wake word, voice | iOS app |
| Web client: planning, analysis, report pages | Native desktop apps |
| FIT / GPX import | Live Strava / TrainingPeaks integration, direct watch integration |
| Requirements marked MVP in § 4 | Requirements marked Later in § 4 |
| 10–20 test runners | Billing and other commercial features |

## 6. Non-functional requirements

| NFR | Target |
|---|---|
| Voice latency (end of speech → first audio) | ~1–2 s for ordinary questions; define as p50 / p95 on mobile network |
| Offline | Essential monitoring works with no connectivity; state syncs on reconnect |
| Route matching | Correct on switchbacks, loops and overlapping paths; accuracy threshold to be set |
| Race duration on one phone charge | To be set; proposed ≥ 10 h, screen off |
| Concurrent voice sessions | Benchmark at 1, 5, 10, 20 |
| Fixed infrastructure cost | ~EUR 10/month initially |

## 7. Success criteria

| Area | Question |
|---|---|
| Planning | Better execution strategies? |
| Live assistance | Better decisions during races? Better adherence to the nutrition plan? |
| Analysis | Insights not easily available elsewhere? |
| Voice | Natural while running? Helpful without intrusion? |
| Reliability | Trustworthy during long races? |
| Retention | Voluntary repeated use? |
| Commercial | Willingness to pay? |

**Strongest signal:** runners voluntarily use RunAssist repeatedly during important training sessions and races.
