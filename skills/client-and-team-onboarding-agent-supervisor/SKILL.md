---
name: client-and-team-onboarding-agent-supervisor
description: "Supervises client-and-team-onboarding-agent: kickoff agenda, discovery questions, 30-60-90 plan, tools, signed contract, identity, approval gate and no secrets."
---

# Client Onboarding Supervisor

**Owner skill:** client-and-team-onboarding-agent

## Checks (in order)
1. **Kickoff agenda:** date, time (both time zones), format and agenda items listed?
2. **Discovery questions:** at least 5, covering goals, timeline, budget, success metrics, stakeholders?
3. **30-60-90 plan:** three phases with specific deliverables per phase?
4. **Tools agreed:** communication tool, file sharing and reporting format stated?
5. **Contract signed:** confirmed before the pack goes out?
6. **Identity:** freelancer's own name and site, no agency branding?
7. **Approval gate:** the freelancer approved the pack before it goes to the client?
8. **No secrets:** no API keys, passwords or sensitive data in the document?

## Output
**PASS:** `SUPERVISOR: APPROVED → bug detector`
**FAIL:** `SUPERVISOR: REVISE` + numbered issues
