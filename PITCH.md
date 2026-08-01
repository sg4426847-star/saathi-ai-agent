# Submission text (copy-paste into the form)

## Problem statement (short)
ASHA/ANM household visits are logged on paper, so PHC supervisors can't verify they happened, fake reporting goes undetected, and there's no real-time picture of underserved villages.

## Pitch (30-second version)
"Saathi turns every ASHA worker's phone into a verification agent. When a worker checks in for a household visit, Saathi cross-checks their GPS against the registered household, flags visits outside working hours or duplicated same-day visits, and — using Gemini — sanity-checks the visit photo against the reported context. Instead of a supervisor reading through paper logs, they get a live feed of verified, flagged, and needs-review visits with plain-language reasoning for every verdict. It's built on tools ASHA workers already carry — no new hardware, and it scales to every PHC in the country."

## One-liner
An AI agent that verifies rural health worker visits in real time — using GPS, timing, and Gemini-powered photo plausibility checks — so PHCs can trust the data instead of drowning in paperwork.

## Why it should score well
- **Analysis (50%)**: solves a real, well-documented gap (ASHA/ANM verification) with a working, multi-signal agent (not a single API call) — GPS + temporal + duplicate + multimodal reasoning, each with explainable output.
- **Votes/Feedback**: it's demo-able in 60 seconds and the "flagged" verdicts are visually obvious and satisfying to watch.
