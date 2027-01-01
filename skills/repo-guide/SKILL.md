---
name: repo-guide
description: "Guides an agent through the Kingdom Claw documentation repository: what the docs cover, which files to read, and how to work without inventing facts."
---

# Kingdom Claw documentation guide

1. Read [AGENTS.md](../../AGENTS.md).
2. Read [README.md](../../README.md).
3. Use the original product overview in [README-ORIGINAL.md](../../README-ORIGINAL.md) when you need the previous README in full.
4. Read the matching document for the task:
   - Identity and doctrine: [IDENTITY.md](../../IDENTITY.md), [SOUL.md](../../SOUL.md), [CONSTITUTION.md](../../CONSTITUTION.md)
   - Startup and memory: [BOOT.md](../../BOOT.md), [MEMORY.md](../../MEMORY.md), [MEMORY-SYSTEM.md](../../MEMORY-SYSTEM.md), [HEARTBEAT.md](../../HEARTBEAT.md)
   - System design: [ARCHITECTURE.md](../../ARCHITECTURE.md), [DATABASE.md](../../DATABASE.md), [SELF-EVOLUTION.md](../../SELF-EVOLUTION.md)
   - Tools and workflow: [TOOLS.md](../../TOOLS.md), [GIT-WORKFLOW.md](../../GIT-WORKFLOW.md), [ROADMAP.md](../../ROADMAP.md)
   - Integration notes: [integration/CLAUDE-CODE-PATTERNS.md](../../integration/CLAUDE-CODE-PATTERNS.md), [integration/HOOKS.md](../../integration/HOOKS.md), [integration/SKILL-FRONTMATTER.md](../../integration/SKILL-FRONTMATTER.md), [integration/ORCHESTRATION-WORKFLOW.md](../../integration/ORCHESTRATION-WORKFLOW.md)
   - License and commercial notes already in this repository: [LICENSE.md](../../LICENSE.md), [LICENSE-ENTERPRISE.md](../../LICENSE-ENTERPRISE.md), [SALES-ONE-PAGER.md](../../SALES-ONE-PAGER.md)
5. This repository has no automated test suite. After changing agent-ready files, run `python3 scripts/agent-ready/check_standard.py .` and `python3 scripts/agent-ready/test_agent_ready.py`.
6. Use only facts already in this repository or supplied by the owner. If something is missing, leave it clearly marked blank in the form required by the agent-ready standard and ask David for it. Do not invent prices, reviews, ratings, user counts, testimonials, awards, or logos.
7. Finish with the four-line completion report defined in [AGENTS.md](../../AGENTS.md).
