---
name: journey-event-evidence
description: "Instrument a game tutorial or product onboarding using automatic stage events, without forms, to compare where people stop between builds."
---

# Journey Event Evidence

1. Pick one journey and one real terminal event. For a game, observe the first accepted move, not a tap that might be rejected. For quote flow, distinguish copying a message, sending a request and the recipient receiving it.
2. Emit automatic stage events from the host product. Use stable stage IDs, build revision and relative timing. No raw user text or identifiers by default. Keep incomplete sessions unresolved unless there is evidence they ended.
3. Compare the same ordered stages and comparable cohorts. Report starts, completion, observed drop-off and unknowns separately. Avoid causal claims from small or unbalanced samples.
4. Suggest the next stage to inspect from the largest observed drop-off. Request notes only when the evidence cannot answer a decision. Replay synthetic fixtures before connecting any production data.

Output: exact stage definitions, denominator, observed outcome, evidence link or fixture, one next check, and what remains unknown.
