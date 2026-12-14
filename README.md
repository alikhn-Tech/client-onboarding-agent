# Client Onboarding Agent: Onboarding Checklist & Kickoff Pack

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757) ![claude.ai](https://img.shields.io/badge/claude.ai-skill-D97757) ![Skills](https://img.shields.io/badge/skills-3-blue) ![Version](https://img.shields.io/badge/version-1.0.0-green)

**Client onboarding agent for Claude: builds a new client's onboarding pack after the contract is signed, with kickoff agenda, discovery questions, 30-60-90 plan, access checklist and welcome email.**

> Part of **[ai-agent-skills](https://github.com/alikhn-Tech/ai-agent-skills)**: 31 free skills for freelancers and small businesses, one install.

## Quick start

```bash
git clone https://github.com/alikhn-Tech/client-onboarding-agent.git && mkdir -p ~/.claude/skills && cp -r client-onboarding-agent/skills/* ~/.claude/skills/
```

Then open Claude Code and ask: "Onboard my new client: [client name], contract signed, scope: [scope]"

**Who it's for:** Freelancers and small agencies who want every new client to start the same professional way.

## What it does

- Stops if the contract isn't signed yet.
- Writes a kickoff agenda in both time zones and at least 5 discovery questions.
- Builds a 30-60-90 plan tied to the contract scope.
- Lists the accesses you need, requested through each platform's own invites, never passwords.
- Drafts a short welcome message for your approval.

## Skills in this repo

| Skill | What it does |
|---|---|
| `client-and-team-onboarding-agent` | Builds the onboarding pack for a new freelance client after the contract is signed: kickoff agenda, discovery questions, 30-60-90 plan, access checklist and welcome message, for the freelancer's GO. |
| `client-and-team-onboarding-agent-supervisor` | Supervises client-and-team-onboarding-agent: kickoff agenda, discovery questions, 30-60-90 plan, tools, signed contract, identity, approval gate and no secrets. |
| `client-onboarding-bug-detector` | Bug detector for client-and-team-onboarding-agent: missing sections, unsigned contract, wrong identity, missing approval and secrets in the onboarding pack. |

## Install

### Claude Code

```bash
git clone https://github.com/alikhn-Tech/client-onboarding-agent.git
mkdir -p ~/.claude/skills
cp -r client-onboarding-agent/skills/* ~/.claude/skills/
```

On Windows, copy each folder inside `skills/` into `%USERPROFILE%\.claude\skills\`. To use the skills in one project only, copy them into that project's `.claude/skills/` folder instead. Start a new Claude Code session and the skills load on their own.

### claude.ai

1. Download this repo (Code → Download ZIP) and unzip it.
2. Zip each folder inside `skills/` on its own (the folder that holds `SKILL.md`).
3. In claude.ai, open Settings, find the Skills section, and upload each zip.

### Set up

- Pairs well with email-follow-up-assistant and freelance-invoice-generator.

## Example prompts

- "Onboard my new client: [client name], contract signed, scope: [scope]"
- "Check this onboarding pack with the supervisor and bug detector"

## Safety by design

These skills draft and check. They never send, post, pay, apply or sign on their own: every output waits for your written approval.

## Contributing

Found a bug or have an idea? Open an issue, or read [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. See [LICENSE](LICENSE).

---

If this skill saves you time, a ⭐ star helps other freelancers find it.

Built by **Ali Khan** · [alikhn.com](https://alikhn.com) · AI automation, web development and growth marketing for small businesses.
