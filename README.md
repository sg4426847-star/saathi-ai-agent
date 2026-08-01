# Saathi — AI Field Verification Agent for Rural Health Workers

**Track:** Public Health — Rural health worker attendance
**Built for:** AI Agent Builder Series 2026 (AI House × Google for Developers)

## The Problem

ASHA and ANM workers across India log household visits on paper. This means:
- Supervisors at PHCs have no way to verify a visit actually happened where and when it was reported.
- Fake or copy-pasted reporting slips through unnoticed.
- PHCs have zero real-time visibility into which villages/households are underserved.

This directly affects maternal health, child immunization, and TB/nutrition tracking in rural India.

## The Solution — Saathi

Saathi is an autonomous verification agent that sits between the ASHA worker's check-in and the PHC dashboard. Instead of trusting a paper log, every visit is verified automatically:

1. **GPS cross-check** — the worker's check-in location is compared against the household's registered coordinates (haversine distance). Visits more than 300m off are flagged.
2. **Temporal reasoning** — visits outside normal working hours (7 AM–7 PM) are flagged as anomalies.
3. **Duplicate detection** — a second visit to the same household on the same day is caught immediately.
4. **Multimodal plausibility check (Gemini)** — when a visit photo is attached, the agent sends the photo + metadata to **Gemini** to sanity-check that the described visit is plausible, producing a confidence score and a human-readable reason.

Every visit gets a verdict: **Verified / Needs Review / Flagged**, with a confidence score and plain-language reasoning — so a PHC supervisor can act on exceptions instead of drowning in paperwork.

## Why this is an agent, not just a form

The system doesn't just collect data — it **reasons**: it weighs multiple independent signals (location, time, duplication, and optionally visual plausibility via Gemini), assigns a confidence score, and produces a human-readable justification for its verdict, the same way a human auditor would triage which visits deserve a closer look.

## Tech Stack

- **Gemini API** (`gemini-2.0-flash`) — multimodal plausibility reasoning over visit metadata + photo
- Vanilla JS/HTML frontend (fast to demo, zero build step, easy to extend to React)
- Designed to extend to: **ADK** (multi-agent orchestration for supervisor escalation workflows), **Vertex AI Agent Engine** (production deployment), **BigQuery** (visit history + anomaly analytics at state scale), **Cloud Run** (hosting the verification API)

## Roadmap (post-hackathon)

- Move rule engine + Gemini calls to a Cloud Run backend (currently client-side for demo speed)
- Multi-agent setup via ADK: a **Verification Agent** (this demo) + a **Supervisor Escalation Agent** that auto-drafts follow-up messages for flagged visits
- BigQuery-backed district heatmap of visit density vs. flagged-rate, for state health department dashboards
- Offline-first PWA mode for low-connectivity villages (queue + sync)

## Running the demo

No build step — just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

Optionally paste a Gemini API key in the app to enable real multimodal analysis (get one free at https://aistudio.google.com/apikey). Without a key, the app runs in rule-based demo mode, which still produces full agent verdicts.

## Demo script (for your video)

1. Show a normal visit → GPS captured near the household → **Verified**, high confidence.
2. Show a visit submitted with GPS far from the household → **Flagged**, agent explains the distance.
3. Show a duplicate visit to the same household same day → **Needs Review / Flagged**.
4. (Optional) Paste a Gemini key, attach a photo, show the AI-generated plausibility reasoning.
5. Close on the impact: this scales to every PHC in the country with zero extra hardware — just phones ASHA workers already carry.
