---
name: client-onboarding-bug-detector
description: "Bug detector for client-and-team-onboarding-agent: missing sections, unsigned contract, wrong identity, missing approval and secrets in the onboarding pack."
---

# Client Onboarding Bug Detector

**Owner:** client-and-team-onboarding-agent

## Bug tests

| # | Test | Pass | Bug if |
|---|---|---|---|
| 1 | Kickoff agenda | Present with date, time, format | Missing or undated |
| 2 | Discovery questions | ≥ 5 questions | Fewer than 5 |
| 3 | 30-60-90 plan | 3 phases with deliverables | Vague or missing |
| 4 | Contract status | Signed before the pack is sent | Pack sent before contract |
| 5 | Identity | Freelancer's own name and site | Agency name or logo |
| 6 | Approval | GO received | Sent without GO |
| 7 | No secrets | No passwords or keys in doc | Sensitive data present |
| 8 | Tools agreed | Comms and file tool stated | Blank |

**All clear:** `BUG DETECTOR: CLEAN ✓ — onboarding pack ready for the freelancer's GO`
