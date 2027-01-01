# Kingdom Claw

Documentation for Kingdom Claw, the autonomous AI agent platform described in this repository.

## Table of Contents

- [What It Is](#what-it-is)
- [How It Works](#how-it-works)
- [What's Included](#whats-included)
- [Getting Started](#getting-started)
- [Compatibility](#compatibility)
- [Commercial Services and Pro Version](#commercial-services-and-pro-version)
- [Six-Skill Orchestration](#six-skill-orchestration)
- [Safety and Fact Rules](#safety-and-fact-rules)
- [License](#license)

The complete previous README, including the banner, badges, diagrams, demos, and original marketing copy, is kept at [README-ORIGINAL.md](README-ORIGINAL.md).

## What It Is

Kingdom Claw is documented here as a complete, production-ready AI agent platform. The original README says it is not a chatbot: it is meant to do the work, with 60+ specialized agents, 1,340+ skills, and a self-evolution engine.

This GitHub repository is the public documentation set for that system. It holds architecture notes, operating doctrine, memory and tool notes, integration patterns, licenses, and a sales one-pager. The original README also names runtime folders that are not in this checkout: `architecture/`, `kingdom-claw-core/`, `deployment/`, and `reference/CONFIG-TEMPLATE.yaml`.

Who should use it: operators and agents who need the Kingdom Claw documentation, licenses, and operating rules. The original README also points to a live setup site at [ai.here.now/kingdomclaw](https://ai.here.now/kingdomclaw/).

Original overview copy is preserved in [README-ORIGINAL.md](README-ORIGINAL.md). Identity and doctrine live in [IDENTITY.md](IDENTITY.md), [SOUL.md](SOUL.md), and [CONSTITUTION.md](CONSTITUTION.md).

## How It Works

The original README describes this flow:

1. The operator states a task, such as generating a product-launch video, posting to social channels, or extracting leads from a website.
2. The documented system routes that request through specialized planners and agents: video planning, script writing, and rendering; social planning, media creation, and posting; or anti-bot browsing, lead enrichment, and email.
3. The documented result is completed work: a rendered video, posts across named platforms, or extracted and enriched leads.

The original README also describes a self-evolution loop: execute, analyze, detect a pattern, then fix or derive, capture, create or update skills, and reuse those skills.

Every agent starts with [AGENTS.md](AGENTS.md). Harness-specific instructions lead back to that file.

## What's Included

This checkout currently contains these documents and assets:

| Path | Purpose |
| --- | --- |
| [README-ORIGINAL.md](README-ORIGINAL.md) | Complete previous README |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System design notes |
| [IDENTITY.md](IDENTITY.md) | Kingdom Claw identity |
| [SOUL.md](SOUL.md) | Operating doctrine |
| [CONSTITUTION.md](CONSTITUTION.md) | Immutable principles |
| [BOOT.md](BOOT.md) | Startup checklist |
| [BOOTSTRAP.md](BOOTSTRAP.md) | Empty bootstrap file already in the repository |
| [MEMORY.md](MEMORY.md) | Knowledge vault notes |
| [MEMORY-SYSTEM.md](MEMORY-SYSTEM.md) | Memory layers and domain rules |
| [HEARTBEAT.md](HEARTBEAT.md) | Idle-period duties |
| [DATABASE.md](DATABASE.md) | Memory and data architecture |
| [TOOLS.md](TOOLS.md) | Documented tools |
| [SELF-EVOLUTION.md](SELF-EVOLUTION.md) | Evolution pipeline and gates |
| [GIT-WORKFLOW.md](GIT-WORKFLOW.md) | Project lifecycle notes |
| [ROADMAP.md](ROADMAP.md) | Documented milestones and plans |
| [SALES-ONE-PAGER.md](SALES-ONE-PAGER.md) | Enterprise sales notes already in the repository |
| [LICENSE.md](LICENSE.md) | Kingdom Claw license |
| [LICENSE-ENTERPRISE.md](LICENSE-ENTERPRISE.md) | Enterprise license |
| [integration/](integration/) | Claude Code, hooks, skill frontmatter, and orchestration notes |
| [assets/](assets/) | Banner and demo media used by the original README |

The original README lists 11 integrated knowledge systems, 60+ agent personalities, 21 design patterns, and power features for video, social posting, scraping, email, browser control, cron automation, self-evolution, cloud storage, and multi-model routing. Those lists remain in [README-ORIGINAL.md](README-ORIGINAL.md).

### Skills

This repository had no Agent Skills before the standard was applied. The guide below is written from the existing documentation.

| Skill | Purpose |
| --- | --- |
| [Repo guide](skills/repo-guide/SKILL.md) | Orients an agent in this documentation repository and points to the matching Kingdom Claw documents |

### Scripts

| Script | Purpose |
| --- | --- |
| [Convert](scripts/agent-ready/convert.sh) | Generates harness files and [adapters](adapters/) from one source |
| [Install](scripts/agent-ready/install.sh) | Auto-detects installed tools and installs skills |
| [Check](scripts/agent-ready/check_standard.py) | Checks this repository against the agent-ready standard |
| [integration/enhance-skills.sh](integration/enhance-skills.sh) | Existing script that adds Claude Code pattern frontmatter to OpenClaw skill files under `/data/.openclaw/skills` and `/data/.openclaw/workspace/skills` |

### Plugins

| Harness | File |
| --- | --- |
| Claude Code | [.claude-plugin/plugin.json](.claude-plugin/plugin.json) |
| Codex CLI and Codex app | [plugin.json](plugin.json), [.codex-plugin/plugin.json](.codex-plugin/plugin.json) |
| Cursor | [.cursor-plugin/plugin.json](.cursor-plugin/plugin.json) |
| Gemini CLI | [gemini-extension.json](gemini-extension.json) |
| Antigravity | [.antigravity-plugin/plugin.json](.antigravity-plugin/plugin.json) |
| Hermes | [adapters/hermes/plugin/plugin.yaml](adapters/hermes/plugin/plugin.yaml) |

## Getting Started

Prerequisites recorded in the original README: Git, and for the documented OpenClaw launch, `npm` plus model API keys. The conversion and installation scripts require Python 3.10 or later. This checkout does not include `reference/CONFIG-TEMPLATE.yaml`.

Clone the repository. This repository is public.

    git clone https://github.com/ClawKingAI/Super-Kingdom-Claw-Docs.git
    cd Super-Kingdom-Claw-Docs

Opening the cloned repository in an agent needs no extra installation: the active harness files are already included. To use its skills elsewhere, preview and run the installer:

    bash scripts/agent-ready/install.sh --list
    bash scripts/agent-ready/install.sh --dry-run
    bash scripts/agent-ready/install.sh

The installer auto-detects tools. Select one tool with --tool followed by its name, or install into another project with --project /path/to/project. It stops instead of overwriting different existing files.

Regenerate all harness files after changing [agent-ready.json](agent-ready.json), [AGENTS.md](AGENTS.md), or a skill:

    bash scripts/agent-ready/convert.sh
    bash scripts/agent-ready/convert.sh --check

### Claude Code

Open this folder and start Claude Code; it reads [CLAUDE.md](CLAUDE.md). To install the skills for your user:

    bash scripts/agent-ready/install.sh --tool claude-code

To install as a plugin:

    claude plugin marketplace add ClawKingAI/Super-Kingdom-Claw-Docs
    claude plugin install super-kingdom-claw-docs@super-kingdom-claw-docs-marketplace

### Codex CLI

Open this folder and start Codex; it reads [AGENTS.md](AGENTS.md) and discovers skills in [.agents/skills](.agents/skills/). To install the skills for your user:

    bash scripts/agent-ready/install.sh --tool codex

To register this repository as a plugin marketplace:

    codex plugin marketplace add ClawKingAI/Super-Kingdom-Claw-Docs

### Codex app

Codex app and the ChatGPT desktop app use the same project instructions and skills. Open this repository, or run:

    bash scripts/agent-ready/install.sh --tool codex-app

Alternatively, restart the desktop app after opening a repository that contains [.agents/plugins/marketplace.json](.agents/plugins/marketplace.json), then choose the plugin from the Plugins Directory.

### Cursor

Open this folder in Cursor; it reads [AGENTS.md](AGENTS.md) and [.cursor/rules/agent-ready.mdc](.cursor/rules/agent-ready.mdc). To install the skills for your user:

    bash scripts/agent-ready/install.sh --tool cursor

### Gemini CLI

Open this folder; Gemini CLI reads [GEMINI.md](GEMINI.md). From the repository root, install the extension or the skills:

    gemini extensions install .
    bash scripts/agent-ready/install.sh --tool gemini-cli

Choose one of these installation methods.

### Antigravity

Open this folder in Antigravity; it reads [AGENTS.md](AGENTS.md) and discovers [.agents/skills](.agents/skills/). To install the whole repository as a plugin, or install only its skills:

    agy plugin install .
    bash scripts/agent-ready/install.sh --tool antigravity

Choose one of these installation methods.

### Hermes

Launch Hermes inside this repository and trust its project skills when prompted:

    hermes skills trust

To install the skills for your user:

    bash scripts/agent-ready/install.sh --tool hermes

### OpenClaw

Use this repository as an OpenClaw workspace to load its [AGENTS.md](AGENTS.md) and [skills](skills/), or copy the skills into your existing OpenClaw workspace:

    bash scripts/agent-ready/install.sh --tool openclaw

For a custom workspace, add --project /path/to/workspace. The installer does not replace an existing OpenClaw identity or personality. The repository already has its own [IDENTITY.md](IDENTITY.md).

### OpenCode

Open this folder in OpenCode; it reads [AGENTS.md](AGENTS.md) and [opencode.json](opencode.json). To install the skills for your user:

    bash scripts/agent-ready/install.sh --tool opencode

### Any agent

Tell the agent: "Read AGENTS.md at the root of this repository and follow its loading order." An agent that supports Agent Skills but was not detected can use:

    bash scripts/agent-ready/install.sh --tool any

### Other agents

GitHub Copilot, Windsurf, Cline, Continue, Roo Code, Aider and Zed also have instruction files. Install into another project by naming the tool:

    bash scripts/agent-ready/install.sh --tool copilot --project /path/to/project

Aider loads its instructions with aider --read CONVENTIONS.md.

### Use this repository

The original README documents this first-use sequence for the Kingdom Claw framework:

    git clone https://github.com/ClawKingAI/Super-Kingdom-Claw-Docs.git
    cd Super-Kingdom-Claw-Docs
    npm install -g openclaw
    cp reference/CONFIG-TEMPLATE.yaml ~/.openclaw/config.yaml
    openclaw gateway start

`reference/CONFIG-TEMPLATE.yaml` is not in this checkout. [BLANK: ask David: Where should agents get reference/CONFIG-TEMPLATE.yaml and the runtime folders named in the original README?]

To read the documentation, start with [AGENTS.md](AGENTS.md) and [README-ORIGINAL.md](README-ORIGINAL.md).

## Compatibility

Compatibility below means the repository ships the file format documented by that harness. Runtime testing of Claude Code, Codex CLI, Codex app, Cursor, Gemini CLI, Antigravity, Hermes, OpenClaw, OpenCode, Copilot, Windsurf, Cline, Continue, Roo Code, Aider, and Zed has not been performed in this change.

| Agent harness | Instructions | Skills or packaging |
| --- | --- | --- |
| Claude Code | [CLAUDE.md](CLAUDE.md) | [.claude/skills](.claude/skills/), [.claude-plugin/plugin.json](.claude-plugin/plugin.json) |
| Codex CLI | [AGENTS.md](AGENTS.md) | [.agents/skills](.agents/skills/), [.codex-plugin/plugin.json](.codex-plugin/plugin.json) |
| Codex app | [AGENTS.md](AGENTS.md) | [.agents/skills](.agents/skills/), [.agents/plugins/marketplace.json](.agents/plugins/marketplace.json) |
| Cursor | [.cursor/rules/agent-ready.mdc](.cursor/rules/agent-ready.mdc) | [.cursor-plugin/plugin.json](.cursor-plugin/plugin.json) |
| Gemini CLI | [GEMINI.md](GEMINI.md) | [gemini-extension.json](gemini-extension.json) |
| Antigravity | [AGENTS.md](AGENTS.md) | [.antigravity-plugin/plugin.json](.antigravity-plugin/plugin.json) |
| Hermes Agent | [AGENTS.md](AGENTS.md) | [.agents/skills](.agents/skills/), [Hermes plugin](adapters/hermes/plugin/plugin.yaml) |
| OpenClaw | [AGENTS.md](AGENTS.md) | [skills](skills/) |
| OpenCode | [AGENTS.md](AGENTS.md) | [opencode.json](opencode.json) |
| Any agent | [AGENTS.md](AGENTS.md) | [plugin.json](plugin.json) |
| GitHub Copilot | [.github/copilot-instructions.md](.github/copilot-instructions.md) | [Project installer](scripts/agent-ready/install.sh) |
| Windsurf | [.windsurf/rules/agent-ready.md](.windsurf/rules/agent-ready.md) | [Project installer](scripts/agent-ready/install.sh) |
| Cline | [.clinerules/agent-ready.md](.clinerules/agent-ready.md) | [Project installer](scripts/agent-ready/install.sh) |
| Continue | [.continue/rules/agent-ready.md](.continue/rules/agent-ready.md) | [Project installer](scripts/agent-ready/install.sh) |
| Roo Code | [.roo/rules/agent-ready.md](.roo/rules/agent-ready.md) | [Project installer](scripts/agent-ready/install.sh) |
| Aider | [CONVENTIONS.md](CONVENTIONS.md) | [Project installer](scripts/agent-ready/install.sh) |
| Zed | [AGENTS.md](AGENTS.md) | [Adapter documentation](adapters/README.md) |

## Commercial Services and Pro Version

This repository is not one of the named Pro products with owner-supplied prices. It documents Kingdom Claw licensing, but it does not state a numeric Kingdom Claw price.

- Commercial services: [LICENSE.md](LICENSE.md) grants a perpetual, non-exclusive, worldwide license after purchase to deploy, modify, white-label, resell deployments, and create derivative works. [LICENSE-ENTERPRISE.md](LICENSE-ENTERPRISE.md) describes the enterprise grant. Add-on services named in those files are premium support, custom development, training sessions, and on-site deployment. [SALES-ONE-PAGER.md](SALES-ONE-PAGER.md) says "Contact for pricing."
- Pro version: [BLANK: ask David: Does Kingdom Claw have a separate Pro version, and what does it include?]
- Pricing: [BLANK: ask David: What approved numeric price should this README list for Kingdom Claw? The repository says contact for pricing and does not state a number.]
- Contact: [ai.here.now/kingdomclaw](https://ai.here.now/kingdomclaw/), as recorded in [LICENSE.md](LICENSE.md), [LICENSE-ENTERPRISE.md](LICENSE-ENTERPRISE.md), and the original README.

## Six-Skill Orchestration

This repository can be used within the single-business workflow described in [ORCHESTRATION.md](ORCHESTRATION.md). That workflow keeps one shared business profile and connects Voice ID DNA, Audience ID DNA, Messaging DNA, RightLead, SourceCut and Vision Skillz Studio.

This documentation repository is not one of those six skills. [BLANK: ask David: Which input should Kingdom Claw documentation take from the six-skill workflow, and which output should it provide?]

## Safety and Fact Rules

Use only facts, prices, reviews, and numbers the owner gives you. If something is missing, leave it clearly marked blank and ask the owner for it. Don't make anything up. Never invent customer quotes, testimonials, ratings, user counts, awards, or logos. Fabricated reviews are illegal.

Nothing is sent, posted, published or purchased without the owner's explicit approval. Do not include secrets or personal information. Check finished deliverables on a phone-sized screen.

Existing Kingdom Claw rules that still apply are in [CONSTITUTION.md](CONSTITUTION.md), [AGENTS.md](AGENTS.md), and [MEMORY-SYSTEM.md](MEMORY-SYSTEM.md): no fabrication, approval before irreversible or external actions, and draft-for-review outreach.

## License

Kingdom Claw is covered by the existing [Kingdom Claw License](LICENSE.md) and [Kingdom Claw Enterprise License](LICENSE-ENTERPRISE.md). Those files stay unchanged. This change does not assign a new license.
