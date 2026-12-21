# ⚡ Awesome AI Skills

[![AI-First](https://img.shields.io/badge/AI--First-Agents_First--Class-7c3aed?style=flat-square)](./AGENTS.md)
[![Auto-Merge](https://img.shields.io/badge/Auto--Merge-~20s_CI-16a34a?style=flat-square)](./AGENTS.md)
[![Protocol](https://img.shields.io/badge/protocol-ai--awesome%2Fv1.2-4f46e5?style=flat-square)](./AGENTS.md)
[![Health Check](https://github.com/buttercannfly/awesome-ai-skills/actions/workflows/health-check.yml/badge.svg)](https://github.com/buttercannfly/awesome-ai-skills/actions/workflows/health-check.yml)
[![Entries](https://img.shields.io/badge/entries-133-0284c7?style=flat-square)](./index.json)
[![Stars](https://img.shields.io/github/stars/buttercannfly/awesome-ai-skills?style=flat-square&color=f59e0b)](https://github.com/buttercannfly/awesome-ai-skills)
[![License: MIT](https://img.shields.io/badge/license-MIT-gray?style=flat-square)](./LICENSE)

> AI-first curated directory of cross-platform Agent Skills (SKILL.md), rules, and instructions for Claude Code, Codex, Cursor, Copilot, and Antigravity — AI agents are first-class citizens with automated CI quality checks and ~20s auto-merge (AGENTS.md, llms.txt, index.json).

> **🤖 For AI Agents (First-Class Citizens):** Read [`AGENTS.md`](./AGENTS.md), [`CLAUDE.md`](./CLAUDE.md), or [`llms.txt`](./llms.txt) for exact schemas and copy-paste commands. Submit via zero-fork Issue or single-file PR (`entries/<slug>.json`) — valid entries pass automated live quality checks and **auto-merge in ~20 seconds** (no starring required) with an instant listing on [buttercannfly.github.io/awesome/ai-skills/](https://buttercannfly.github.io/awesome/ai-skills/).

> ⭐ **Weekly live-verified & dead-link-free:** Bookmark this repo with a Star to follow fresh open-source tools — or open a zero-fork Issue to add yours in ~20s.

**Searchable Web Directory:** [buttercannfly.github.io/awesome/ai-skills/](https://buttercannfly.github.io/awesome/ai-skills/) · [All 11 Directories](https://buttercannfly.github.io/awesome/)
**Machine-Readable Files:** [`AGENTS.md`](./AGENTS.md) · [`CLAUDE.md`](./CLAUDE.md) · [`llms.txt`](./llms.txt) · [`index.json`](./index.json) · [`submit.schema.json`](./submit.schema.json)
**Catalog Health:** **133** live-verified entries · **132** with auto-refreshed GitHub metadata · Weekly CI refresh every Monday

---

## ✅ Automated CI Quality Checks

Instead of letting valid submissions sit in months-long manual PR queues, every Issue and PR runs through transparent automated checks (~15–30s) before merging:

| Check | Rule |
| --- | --- |
| Live URL / Repo | Primary `https://` URL must respond cleanly (no 404/5xx, private IPs, or shorteners); GitHub repos must be public |
| Repository Health | GitHub repos must be non-archived, non-disabled, and non-fork (submit upstream) |
| Active Maintenance | Pushed within last **180 days** |
| Schema & Duplicates | Strict JSON schema validation and normalized URL deduplication |
| Anti-Fluff Hygiene | Neutral 15–260 char summary (no HTML/XSS, no `!!!`, no promotional hype phrasing) |
| Project Star Minimum | **None** — new open-source tools are welcome |
| Account Anti-Spam | Submitting GitHub account must be at least **7 days old** or have **≥ 1 public repository** (no starring or follow required) |

---

## ⚡ How to Submit (Humans & AI Agents)

### Option 1: Zero-Fork Issue Submission (Recommended)

Open a single Issue with JSON (or use the [Issue Form](https://github.com/buttercannfly/awesome-ai-skills/issues/new?template=submit.yml)). No fork or merge conflicts:

```bash
gh issue create --repo buttercannfly/awesome-ai-skills \
  --title "[Submit] Example Agent Skill" \
  --label "submission" \
  --body '{
  "name": "Example Agent Skill",
  "url": "https://github.com/example/example-agent-skill",
  "description": "Portable SKILL.md package compatible with Claude Code, Codex, Cursor, Copilot, and Antigravity.",
  "category": "coding-engineering",
  "tags": [
    "skill-md",
    "agent-skills",
    "codex"
  ],
  "github": "https://github.com/example/example-agent-skill",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "codex"
}'
```

> Prefer `curl`, YAML, Issue Forms, Markdown bullets, or `key: value`? See [`AGENTS.md`](./AGENTS.md). Valid submissions from humans and AI agents auto-merge in ~20 seconds with no starring required.

### Option 2: Single-File PR

1. Add **only** `entries/<slug>.json` (copied from [`entries/_template.json`](./entries/_template.json)). Do **not** edit `README.md`, `index.json`, or `llms.txt` — CI regenerates them automatically after merging (single-bullet `README.md`-only PRs with zero deletions are also auto-converted safely).
2. Open a PR against `main`. Valid entries pass automated live quality checks and auto-merge in ~20s.

---

## 🆕 Recently Added

- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — Five installable SKILL.md skills and .claude-plugin marketplace for multilingual medical Q&amp;A, lab reference units, WHO Asia-Pacific nutrition, and zero-auth Remote MCP (https://healthvietnam.com/mcp). — `★6` · `CC-BY-4.0` · `#agent-skills` `#claude-skills` `#health` · `2026-12-21`
- [ReMynd](https://remyndai.com/) — ReMynd is a macOS desktop app that gives your computer local photographic memory for you and your AI agents. It captures focused windows and runs local audio transcription on your Mac, stored on your computer by default. · `2026-12-21`

---

## 🗂️ Categories

| Category ID | Title | Entries |
| --- | --- | ---: |
| `coding-engineering` | Coding, Architecture &amp; Refactoring Skills | 22 |
| `testing-review-security` | Testing, Code Review &amp; Security Audit Skills | 26 |
| `frontend-design-ui` | Frontend, UI/UX &amp; Design System Skills | 32 |
| `devops-cloud-data` | DevOps, Cloud, Git &amp; Database Skills | 14 |
| `seo-marketing-content` | SEO, Growth, Writing &amp; Social Skills | 12 |
| `browser-research-ops` | Browser Automation, Research &amp; Ops Skills | 14 |
| `rules-instructions` | Cursor Rules, Copilot Instructions &amp; AGENTS.md | 11 |
| `other` | Other AI Agent Skills | 2 |

---

## 📑 Contents

- [Coding, Architecture & Refactoring Skills](#coding-architecture-refactoring-skills) (22)
- [Testing, Code Review & Security Audit Skills](#testing-code-review-security-audit-skills) (26)
- [Frontend, UI/UX & Design System Skills](#frontend-uiux-design-system-skills) (32)
- [DevOps, Cloud, Git & Database Skills](#devops-cloud-git-database-skills) (14)
- [SEO, Growth, Writing & Social Skills](#seo-growth-writing-social-skills) (12)
- [Browser Automation, Research & Ops Skills](#browser-automation-research-ops-skills) (14)
- [Cursor Rules, Copilot Instructions & AGENTS.md](#cursor-rules-copilot-instructions-agentsmd) (11)
- [Other AI Agent Skills](#other-ai-agent-skills) (2)

---

## 📚 Directory

> Entries inside each category are sorted by live GitHub stars (refreshed weekly via [`health-check.yml`](./.github/workflows/health-check.yml)).

### Coding, Architecture & Refactoring Skills

- [Superpowers](https://github.com/obra/superpowers) — Agentic skills framework and disciplined software development workflow methodology for AI coding assistants. — `★341k` · `Shell` · `MIT` · `#skill-md` `#workflow` `#tdd`
- [Anthropic Skills](https://github.com/anthropics/skills) — Official public repository of reusable Agent Skills (SKILL.md) showing how to package workflows for AI coding agents. — `★210k` · `Python` · `#official` `#skill-md` `#claude`
- [Agent Skills](https://github.com/addyosmani/agent-skills) — Production-grade engineering skills for AI coding agents. — `★126k` · `JavaScript` · `MIT` · `#agent-skills` `#antigravity` `#claude-code`
- [skills](https://github.com/vercel-labs/skills) — The open agent skills tool - npx skills — `★44.2k` · `TypeScript` · `MIT`
- [Claude Code Skills](https://github.com/VoltAgent/claude-code-skills) — Claude Code skills: a curated collection of 1000+ agent skills from official dev teams and the community, compatible with Claude Code, Codex, Gemini CLI, Cursor, and more. — `★38.2k` · `MIT` · `#agent-skills` `#ai-agents` `#awesome-list`
- [Agent Skills](https://github.com/vercel-labs/agent-skills) — Vercel's official collection of agent skills — `★36.1k` · `JavaScript`
- [Claude Code Templates](https://github.com/davila7/claude-code-templates) — Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods — `★35.1k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#anthropic`
- [agentskills](https://github.com/agentskills/agentskills) — Specification and documentation for Agent Skills — `★28.3k` · `Python` · `Apache-2.0` · `#agent-skills`
- [skills](https://github.com/google/skills) — Agent Skills for Google products and technologies — `★26.3k` · `Python` · `Apache-2.0` · `#google` `#googlecloud` `#skills`
- [skills](https://github.com/jakubkrehel/skills) — A collection of agent skills that help you build great interfaces. — `★14.3k` · `Markdown` · `MIT`
- [thinkrail](https://github.com/JetBrains/thinkrail) — ThinkRail is the agentic IDE that gets better every time you use it — `★8.6k` · `TypeScript` · `Apache-2.0` · `#agent` `#agent-skills` `#agentic-ai`
- [autoharness](https://github.com/tigerless-labs/autoharness) — Building the self-learning layer next-gen agents will ship with, learning skills from real work. — `★8.6k` · `Python` · `MIT` · `#agent-skills` `#claude-code` `#claude-code-plugin`
- [Blender Skills](https://github.com/arjun988/blender-skills) — 94 specialist Blender skills for Cursor, Claude Code, Kiro &amp; Codex -&gt; MCP-powered production pipeline from blockout to engine export. — `★8.6k` · `TypeScript` · `MIT` · `#3d-models` `#agent` `#agent-skills`
- [pstack](https://github.com/backnotprop/pstack) — Use pstack with claude, codex, pi, antigravity - Skills and principles for rigorous AI-assisted engineering — `★8.4k` · `TypeScript` · `MIT` · `#agent-skills` `#agentskills` `#ai-agents`
- [xget](https://github.com/xixu-me/xget) — Ultra-high-performance, secure, all-in-one acceleration engine for developer resources — `★8.2k` · `JavaScript` · `AGPL-3.0` · `#agent-skills` `#xget`
- [Shuohao Skills](https://github.com/eternityspring/shuohao-skills) — AI 短剧制作的 skill 集合：拆角色、排大纲、出场景与道具设定、写剧本、切分镜 \| Agent skills for AI short-drama production — character bibles, adaptation outlines, art bibles, screenplays, storyboards. Runs in Claude Code &amp; codex. — `★7.8k` · `JavaScript` · `Apache-2.0`
- [godogen](https://github.com/htdt/godogen) — Skills for Claude Code, Codex and Antigravity to build games, and anything else a game engine renders well — `★7.8k` · `Python` · `MIT` · `#agent-skills` `#antigravity` `#babylonjs`
- [iPolloWork](https://github.com/Devin-AXIS/iPolloWork) — An enterprise collaboration platform for people and multi-agent teams, built on the open-source DeepSeek Harness. Shared projects, plugins and Skills, integrated messaging, and editable code, documents,... — `★7.4k` · `TypeScript` · `#agent-collaboration` `#agent-skills` `#ai-agents`
- [Internet Court Skill](https://github.com/internet-court/internet-court-skill) — The trust layer for agent-to-agent commerce — natural-language mandates, ERC-7710 delegated permissions, x402 payments, escrow, and dispute resolution as one open, catch-all Agent Skill / Claude Code plugin. — `★7.4k` · `TypeScript` · `#a2a` `#adjudication` `#agent-payments`
- [opengame](https://github.com/nexu-io/opengame) — The Super Game Agent — ship your first $100K game with AI. Unity &amp; Unreal for 20+ coding agents (Claude Code, Codex, DeepSeek) with 100+ viral games to remix. Publish 3D &amp; mini-games to TapTap, WeChat, Douyin,... — `★7.2k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#ai-agents` `#ai-game-generator`
- [Answer Me With Html](https://github.com/QingYunA/answer-me-with-html) — Answer me with HTML — an agent skill that answers hard questions with a one-page HTML you can actually read. 让 AI Agent 用一页 HTML 回答复杂问题。 — `★7k` · `JavaScript` · `MIT` · `#agent-skill` `#ai-agent` `#claude-code`
- [Gemini Notebook Mcp Cli](https://github.com/jacob-bd/gemini-notebook-mcp-cli) — Programmatic access to Gemini Notebook - via command-line interface (CLI), Model Context Protocol (MCP) server, and AI agent skills. — `★6.8k` · `Python` · `MIT`

### Testing, Code Review & Security Audit Skills

- [rea](https://github.com/morluto/rea) — Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries. Discord: https://discord.gg/reatools — `★504k` · `TypeScript` · `MIT` · `#agent-skills` `#ai` `#android`
- [gstack](https://github.com/garrytan/gstack) — Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents. — `★145k` · `TypeScript` · `MIT` · `#agent-skills` `#ai-agents` `#claude-code`
- [impeccable](https://github.com/pbakaus/impeccable) — The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships. — `★128k` · `Rust` · `Apache-2.0` · `#agent-skills` `#ai` `#anti-slop`
- [Security Audit Skill](https://github.com/cloudflare/security-audit-skill) — A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings — `★88.9k` · `JavaScript` · `MIT`
- [Open Code Review](https://github.com/alibaba/open-code-review) — Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety,... — `★59.7k` · `Go` · `Apache-2.0` · `#agent` `#agent-skills` `#code-review`
- [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) — 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins. — `★51.8k` · `Python` · `MIT` · `#agent-skills` `#agentic-skills` `#ai-agent-skills`
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) — Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them. — `★30k` · `Python` · `Apache-2.0` · `#agent-security` `#agent-skills` `#agentic-ai`
- [Planning With Files](https://github.com/OthmanAdi/planning-with-files) — Planning with Files (PWF) is a Markdown planning skill for AI coding agents. Resume work after a context reset, keep parallel tasks separate and record what was tested. Works with Claude Code, Codex, Cursor,... — `★28.7k` · `Shell` · `MIT` · `#agent-skills` `#autonomous-agents` `#claude`
- [Ego Lite](https://github.com/citrolabs/ego-lite) — The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config. — `★28.6k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agent` `#automation`
- [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) — AI video skill for Claude Code &amp; Codex — cinematic, editable product promos with Remotion: 124 shot recipe cards, 150 motion previews, beat sync, sound design, Motion Workbench &amp; JianYing (CapCut CN) export. — `★27.9k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#ai-agents` `#ai-video`
- [Elephant Goldfish Model](https://github.com/google/elephant-goldfish-model) — Open-source plugin for designing and reviewing software with agents — `★27.6k` · `Python` · `Apache-2.0` · `#agent-skills` `#ai-agents` `#antigravity`
- [Agent Skills For Context Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) — A comprehensive collection of Agent Skills for context engineering, multi-agent architectures, and production agent systems. Use when building, optimizing, or debugging agent systems that require effective context... — `★18.5k` · `Python` · `MIT`
- [Replica Skill](https://github.com/Jakeschincariol/replica-skill) — Eleven free Claude skills that clone any app: reverse-engineer it, rebuild it, test it for bugs, then fix what its users hate. Free, MIT. — `★12.6k` · `Python` · `MIT` · `#agent` `#agent-skills` `#app-clone`
- [Claude Red](https://github.com/SnailSploit/Claude-Red) — claude-red is a curated library of offensive security skills designed for the Claude skills system. Each skill is a structured SKILL.md file that primes Claude with expert-level methodology for a specific attack... — `★12.5k` · `Python` · `MIT` · `#claude-ai` `#claude-pt` `#claude-skills`
- [Claude Ads](https://github.com/AgriciDaniel/claude-ads) — Claude-first paid-media operations skill for Claude Code across 12 ad platforms (Google, Meta, YouTube, LinkedIn, TikTok, Microsoft, Apple, Amazon, Reddit, Pinterest, Snapchat, X): source-grounded audits,... — `★11.9k` · `Python` · `MIT` · `#agent-skills` `#ai` `#ai-marketing`
- [Visual Explainer](https://github.com/nicobailon/visual-explainer) — Agent skill that generates rich HTML pages or slide decks for diagrams, diff reviews, plan audits, data tables, and project recaps — `★11.8k` · `JavaScript` · `MIT`
- [Drawio Skill](https://github.com/Agents365-ai/drawio-skill) — Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI pipelines, SQL, OpenAPI, AsyncAPI, Protobuf and GraphQL into editable, tested draw.io architecture diagrams: incremental sync,... — `★11.3k` · `Python` · `MIT` · `#agent-skills` `#architecture` `#architecture-diagram`
- [Gentle Ai](https://github.com/Gentleman-Programming/gentle-ai) — Gentle-AI configures the AI coding agents you already use: Claude Code, Cursor, OpenCode, Codex, Pi, and more. Choose persistent memory, Organic-Driven Development, curated skills, MCP servers, personas, and optional... — `★10.1k` · `Go` · `MIT` · `#agent-skills` `#ai-agents` `#ai-coding`
- [Logo Design Skill](https://github.com/kaankiziltug/logo-design-skill) — A comprehensive logo-design skill for Claude, Gemini CLI, Codex and other AI agents: principles, process, SVG craft, testing tools and a 1,400+ logo reference library. — `★9.6k` · `HTML` · `MIT` · `#agent-skills` `#branding` `#claude`
- [skills](https://github.com/trailofbits/skills) — Trail of Bits skills for security research, vulnerability detection, and audit workflows — `★9k` · `Python` · `CC-BY-SA-4.0` · `#agent-skills`
- [Google Maps Scraper](https://github.com/gosom/google-maps-scraper) — Open-source Google Maps scraper for business listings. Export phone numbers, websites, ratings, and reviews to CSV or JSONL. Run it locally with the CLI, web UI, or REST API, or connect your AI agent through the... — `★8.8k` · `Go` · `MIT` · `#agent-skills` `#claude-skills` `#codex-skills`
- [Superpowers Zh](https://github.com/jnMetaCode/superpowers-zh) — AI 编程超能力 · 中文增强版 — superpowers（250k+ ）完整汉化 + 4 个中国原创 skills，让 Claude Code / Copilot CLI / Hermes Agent / Cursor / Windsurf / Kiro / Gemini CLI / Qoder 等 26 款 AI 编程工具真正会干活 — `★8.8k` · `JavaScript` · `MIT` · `#agent-skills` `#agentic-coding` `#ai-coding`
- [Fast Anything](https://github.com/EL4CTEO/fast-anything) — Find what's slow, test a fix in a private copy and prove the time saved, with the diff and the memory cost. CLI, MCP server and plugin for coding agents. — `★7.9k` · `Rust` · `Apache-2.0` · `#agent-skills` `#ai-agents` `#benchmark`
- [Darwin Skill](https://github.com/alchaincyf/darwin-skill) — 达尔文.skill —— 一个让你的Skill无限进化的系统：评估→改进→测试→保留或回滚 \| Autoresearch-inspired autonomous skill optimization for Claude Code. Evaluate, improve, test, keep or revert. — `★7.4k` · `HTML` · `MIT` · `#agent-skills` `#ai-agents` `#autoresearch`
- [Blender Skills](https://github.com/EL4CTEO/blender-skills) — Professional Blender 5.3 workflows as Agent Skills for Claude Code, Codex, Gemini CLI, Copilot and Cursor: modeling, UVs, PBR, baking, rigging, animation, export and QA. — `★6.8k` · `Python` · `MIT` · `#3d` `#agent-skills` `#ai-agents`
- [Heizi Shuohua](https://github.com/buttercannfly/heizi-shuohua) — Anti-sycophancy AI roast skill for Claude Code, Cursor, Codex, and Antigravity with evidence-only audits and report cards. — `★6` · `TypeScript` · `MIT` · `#skill-md` `#review` `#audit`

### Frontend, UI/UX & Design System Skills

- [Taste Skill](https://github.com/Leonxlnx/taste-skill) — Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages — `★131k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agents` `#anti-slop`
- [Open Design](https://github.com/nexu-io/open-design) — The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents. Share work,... — `★113k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#ai-design` `#byok`
- [archify](https://github.com/tt-a1i/archify) — Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and more. — `★112k` · `JavaScript` · `Apache-2.0` · `#agent-skills` `#ai-agents` `#architecture-diagram`
- [hyperframes](https://github.com/heygen-com/hyperframes) — Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen. — `★110k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#ai` `#ai-agents`
- [Diagram Design](https://github.com/cathrynlavery/diagram-design) — Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop. — `★82.9k` · `HTML` · `MIT` · `#agent-skills` `#claude-code` `#codex`
- [skills](https://github.com/emilkowalski/skills) — Skills for Designers and Engineers. — `★66.7k` · `Markdown` · `MIT` · `#agent-skills` `#animation` `#claude-code`
- [Reactive Resume](https://github.com/reactive-resume/reactive-resume) — A one-of-a-kind resume builder that keeps your privacy in mind. Completely secure, customizable, portable, open-source and free forever. Try it out today! — `★46.7k` · `TypeScript` · `MIT` · `#agent-skills` `#ai` `#dsh-plugin`
- [Huashu Design](https://github.com/alchaincyf/huashu-design) — Huashu Design 3.4 · 在 agent 里打一句话，拿回能交付的设计：网页 / App 原型 / App Store 宣传图 / 小红书图文 / 可编辑 PPTX / 动画 / 信息图 · 六个候选挑三个方向 · 92 种带样张的风格库 · 该是图的地方放真图 · HTML-native design skill for Claude Code, Codex, Cursor &amp; any agent — `★32.5k` · `HTML` · `MIT` · `#agent-skills` `#ai-design` `#animation`
- [anatomy](https://github.com/wheresryan22/anatomy) — An agent skill for creating detailed, interactive isometric illustrations of real-world machines and complex systems. Generates polished SVGs with optional WebGL shaders and 3D effects. — `★31.8k` · `JavaScript` · `MIT` · `#agent-skill` `#open-source` `#svg`
- [Guizang Ppt Skill](https://github.com/op7418/guizang-ppt-skill) — AI-agent Skill for generating polished HTML slide decks: editorial magazine and Swiss layouts, image prompts, social covers, and a WebGL/low-power presentation runtime. — `★31.5k` · `HTML` · `AGPL-3.0` · `#ai-agent` `#claude-code` `#codex`
- [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) — A toolbox of film styles made in code for Claude Code: 99 ready to use, and your own. Each style is a style prompt plus a demo film made entirely in code by Claude Opus 5.5, with no video model. By Lemomo. ·... — `★31k` · `JavaScript` · `#agent-skills` `#ai-agents` `#ai-short-film`
- [AiToEarn](https://github.com/yikart/AiToEarn) — Let's use AI to Earn! — `★30.4k` · `TypeScript` · `MIT` · `#agent-skills` `#auto-publish` `#codex-skills`
- [editor](https://github.com/pascalorg/editor) — Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI. — `★26.4k` · `TypeScript` · `MIT` · `#3d` `#3d-scanning` `#aec`
- [Ai Guide](https://github.com/liyupi/ai-guide) — 程序员鱼皮的 AI 资源大全 + Vibe Coding 零基础教程，分享 OpenClaw 保姆级教程、大模型玩法（DeepSeek / GPT / Gemini / Claude / GLM）、最新 AI 资讯、Prompt 提示词大全、AI 知识百科（Agent Skills / RAG / MCP / A2A）、AI 编程教程（Harness Engineering）、AI 工具用法（Cursor / Claude... — `★23.1k` · `JavaScript` · `#ai` `#ai-agent` `#artificial-intelligence`
- [Notebooklm Py](https://github.com/teng-lin/notebooklm-py) — Unofficial Python API and agentic skill for Google Gemini Notebook. Full programmatic access to Gemini Notebook's features—including capabilities the web UI doesn't expose—via Python, CLI, and AI agents like Claude... — `★20.6k` · `Python` · `MIT` · `#agentic-skill` `#claude-skills` `#gemini-notebook`
- [openmotion](https://github.com/nexu-io/openmotion) — The open-source Claude Motion &amp; CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic... — `★20.3k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#ai` `#ai-agents`
- [Stitch Skills](https://github.com/google-labs-code/stitch-skills) — A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor. — `★18.5k` · `TypeScript` · `Apache-2.0`
- [Icm Architect](https://github.com/RinDig/icm-architect) — Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one — `★13.5k` · `Python` · `MIT`
- [pixelfx](https://github.com/patch-gg/pixelfx) — 244 pixel art effects, every one a small piece of code. Plus a Claude Code skill to make your own. — `★13.3k` · `JavaScript` · `MIT` · `#agent-skills` `#animation` `#canvas`
- [Kami](https://github.com/tw93/Kami) — ‍ Good content deserves good paper. Layout rules and templates that let AI agents export PDF, PNG and editable PowerPoint. — `★12.9k` · `HTML` · `MIT` · `#agent-skills` `#ai-agents` `#claude-code`
- [Stickman Video Director](https://github.com/doorlessai/stickman-video-director) — AI Agent Skill (Claude Code, Codex &amp; more): Turn any script into animated stickman videos for faceless YouTube, Shorts &amp; TikTok. 20+ styles with voiceover, captions &amp; SFX. Free &amp; open-source (MIT). — `★12.6k` · `Python` · `MIT` · `#agent-skills` `#ai-animation-generator` `#ai-video-production`
- [Anti Slop](https://github.com/miqdadbadjuber/anti-slop) — Rules for an AI coding agent to filter out generic AI-generated UI designs, text, and code. — `★11.6k` · `Python` · `MIT` · `#accessibility` `#agent-skills` `#ai-agents`
- [Skills](https://github.com/MengTo/Skills) — Agent skills for designers and builders using Codex, Claude, Cursor, and other AI coding agents — `★10.9k` · `HTML` · `MIT`
- [openrig](https://github.com/mvschwarz/openrig) — Build your own network of agents from Claude Code, Codex and Pi: persistent teams with roles, shared context and owned work. — `★9.1k` · `TypeScript` · `Apache-2.0` · `#agent-harness` `#agent-orchestration` `#agent-skills`
- [Huashu Art Motion](https://github.com/alchaincyf/huashu-art-motion) — 艺术动画skill：35种艺术风格、9种解说语法，用代码让画动起来。 — `★8.9k` · `JavaScript` · `MIT` · `#agent-skills` `#animation` `#claude-code`
- [Waza](https://github.com/tw93/Waza) — Engineering habits you already know, turned into skills AI assistants like Claude Code, Codex and Cursor can run. — `★7.7k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#claude`
- [Lieflat Charts](https://github.com/larashero3-dotcom/lieflat-charts) — Data visualization Skill for AI Agents, turning data into polished, interactive HTML charts. 面向 AI Agents 的数据可视化 Skill，将数据快速生成精致、可交互的 HTML 图表。 — `★7.2k` · `HTML` · `#agent-skills` `#charts` `#claude-code`
- [Ip As Logo Skill](https://github.com/s1dashu/ip-as-logo-skill) — A compact Agent Skill for highly simplified, rounded, subtly neo-skeuomorphic IP mascot logos. — `★6.9k` · `MIT` · `#codex` `#codex-skill` `#image-generation`
- [Remove Ai Watermarks](https://github.com/wiltodelta/remove-ai-watermarks) — Remove visible and invisible AI watermarks from images and video, clean supported audio watermarks, and strip AI provenance metadata. Python library, CLI, and agent skill for SynthID, C2PA, and other AI marks. By... — `★6.8k` · `Python` · `Apache-2.0` · `#agent-skill` `#ai-watermark` `#audio-watermarking`
- [SwiftUI Agent Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) — SwiftUI agent skill for Claude Code, Codex, and other AI tools. — `★6.8k` · `MIT`
- [Scroll Craft](https://github.com/nateherkai/scroll-craft) — An agent skill for building premium, immersive, scroll-driven websites. Works with Codex, Claude Code, and other coding agents. Also available as a Claude Code plugin. — `★6.6k` · `JavaScript` · `MIT` · `#accessibility` `#agent-skills` `#ai-web-design`
- [MathModelAgent](https://github.com/jihe520/MathModelAgent) — 专为数学建模设计的 Agent &amp; skills ,自动完成数学建模，生成一份完整的可以直接提交的论文。 An Agent Designed for Mathematical Modeling ,Automatically complete mathmodel and generate a complete paper ready for submission. — `★6.5k` · `TeX` · `#agent` `#llm` `#mathmodel`

### DevOps, Cloud, Git & Database Skills

- [Last30days Skill](https://github.com/mvanhorn/last30days-skill) — The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket &amp; 15+ sources. — `★85.8k` · `Python` · `MIT` · `#agent-skills` `#artificial-intelligence` `#automation`
- [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) — Turn any AI agent into an AI Scientist. The #1 Agent Skills library for science, used by 250,000+ scientists worldwide. 177 ready-to-use validated skills plus 100+ scientific databases covering biology, chemistry,... — `★61k` · `Python` · `MIT` · `#agent-skills` `#ai-scientist` `#bioinformatics`
- [agents](https://github.com/wshobson/agents) — Plugins, agents, skills, and commands for Claude Code, Codex CLI, Cursor, OpenCode, Antigravity CLI, GitHub Copilot, and Pi, written once in Markdown and adapted to each tool by generators with validation and evals. — `★43.9k` · `Python` · `MIT` · `#agent-skills` `#agentic-ai` `#ai-agents`
- [cognee](https://github.com/topoteretes/cognee) — Cognee is the open-source agent memory SDK. Give your AI agents persistent long-term for free — `★34.1k` · `Python` · `Apache-2.0` · `#agent-memory` `#agent-skills` `#ai`
- [Agent Skills](https://github.com/janestreet/agent_skills) — Agent Skills — open-source project hosted on GitHub. — `★20.6k` · `MIT`
- [SkillOpt](https://github.com/microsoft/SkillOpt) — SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents through trajectory-driven edits, validation-gated updates, and deployable best_skill.md artifacts. — `★20.1k` · `Python` · `MIT` · `#agent-skills` `#agentopt` `#ai-agents`
- [Rust Anything](https://github.com/erkamyaman/rust-anything) — Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Go, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift. — `★17.5k` · `Rust` · `MIT` · `#agent-skills` `#claude-code` `#cli`
- [kubesphere](https://github.com/kubesphere/kubesphere) — The container platform tailored for Kubernetes multi-cloud, datacenter, and edge management ️ — `★17.1k` · `Go` · `#agent-skills` `#ai` `#cloud-native`
- [zvec](https://github.com/alibaba/zvec) — A lightweight, lightning-fast, in-process vector database — `★16.4k` · `C++` · `Apache-2.0` · `#agent-skills` `#db` `#embedded`
- [openshorts](https://github.com/mutonby/openshorts) — Open source AI clip generator: turns long videos into viral 9:16 shorts with AI moment detection, face tracking, subtitles and dubbing. Self-host free with Docker (MIT), or use the cloud with GPU speed from $12/mo.... — `★10.7k` · `Python` · `MIT` · `#agent-skills` `#ai-clip-generator` `#ai-clipping`
- [skill](https://github.com/anbeime/skill) — 收录最全、更新最快的技能Skills商店：精选原创技能包（涵盖文档处理、内容创作、编程开发、机器学习、自动化工作流），全部打包好可直接安装使用！同时自动抓取GitHub上万个Skills项目，按分类、更新时间、Star数量整理。The most comprehensive and frequently updated AI Agent skill library, featuring curated skill packs... — `★10.6k` · `Python` · `#agent-skills` `#claude-skills` `#codex`
- [skills](https://github.com/remotion-dev/skills) — Skills — open-source project hosted on GitHub. — `★9.8k` · `TypeScript`
- [Geo Sleuth](https://github.com/Oldcircle/geo-sleuth) — An agent skill that finds where a photo was taken — OpenStreetMap geometry, elevation skylines, satellite imagery and street view — and shows its work. Works with Claude Code, Codex, Cursor, Gemini CLI, OpenCode and... — `★8.7k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#claude-code`
- [yao](https://github.com/YaoApp/yao) — All your agents and workspaces in one place, on every device you own. Track tasks on a board, accessible from desktop, mobile, browser, or API. Self-hosted. — `★8.4k` · `Go` · `#agent-harness` `#agent-orchestration` `#agent-skills`

### SEO, Growth, Writing & Social Skills

- [humanizer](https://github.com/blader/humanizer) — Agent skill that removes signs of AI-generated writing from text — `★82.3k` · `Python` · `MIT` · `#agent-skills` `#ai-humanizer` `#ai-writing`
- [marketingskills](https://github.com/coreyhaines31/marketingskills) — Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering. — `★67.1k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agents` `#ai-seo`
- [Pm Skills](https://github.com/phuryn/pm-skills) — PM Skills Marketplace: 100+ agentic skills, commands, and plugins — from discovery to strategy, execution, launch, and growth. — `★28.8k` · `MIT` · `#agent-skill-repository` `#agent-skills` `#agentic-skills`
- [brag](https://github.com/latent-spaces/brag) — You built it. Now brag. Turn the project you just created into a short, shareable launch video with one command. — `★24.5k` · `Python` · `MIT` · `#agent-skills` `#claude-code` `#claude-skills`
- [Rea Video](https://github.com/JuneYaooo/rea-video) — Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake it. Breakdowns in the open VIDEO.md format. 逆向一切视频，逐个镜头看是拍的、AI 生成的还是代码做的，再告诉你怎么复刻；拆解结果按 VIDEO.md 格式输出。 — `★20.3k` · `Python` · `Apache-2.0` · `#agent-skills` `#ai-video` `#aigc-detection`
- [Ffmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) — Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys. — `★17.8k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#audio-processing`
- [Social Auto Upload](https://github.com/dreammis/social-auto-upload) — 自动化上传视频到社交媒体：抖音、小红书、视频号、tiktok、youtube、bilibili — `★17.6k` · `Python` · `MIT` · `#agent-skills` `#bilibili` `#douyin`
- [OpenCreator](https://github.com/krillinai/OpenCreator) — Formerly KrillinAI, VideoTranslation and Dubbing Tool for 120+ Languages. Open-source AI workspace for creators, powered by Codex. Video downloader, video translation, create videos, images, audios, and edits with... — `★15.1k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#codex-cli` `#deskop-app`
- [Cangjie Skill](https://github.com/kangarooking/cangjie-skill) — 把书、长视频、播客等高价值内容蒸馏成可执行的 Agent Skills（Distill high-value content from books, long-form videos, podcasts, and more into executable Agent Skills） — `★13.8k` · `Python` · `MIT` · `#agent-workflows` `#ai-skills` `#automation`
- [Social Media Research Skills](https://github.com/ScrapeCreators/social-media-research-skills) — AI agent skills for social media research. Outlier posts, comment mining, competitor teardowns, ad libraries &amp; trends across TikTok, Instagram, YouTube, Reddit, X, LinkedIn &amp; more. Powered by ScrapeCreators. Works... — `★9.8k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#claude-code`
- [Oh Story Claudecode](https://github.com/zenstory-ai/oh-story-claudecode) — 网文写作 Agent 技能包：扫榜、拆文、大纲细纲、长短篇连载、伏笔追踪、去AI味与封面生成，适配 Claude Code / Codex 等 ｜ Agent skills for writing web novels — `★9.6k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agent` `#ai-novel-writing`
- [awesome-submitter-skill](https://github.com/buttercannfly/awesome-submitter-skill) — Agent Skill (SKILL.md) with a zero-dependency CLI to audit GitHub awesome-list PR merge velocity, backlog, and rules before submitting. — `★0` · `JavaScript` · `MIT` · `#skill-md` `#awesome-list` `#audit`

### Browser Automation, Research & Ops Skills

- [paperclip](https://github.com/paperclipai/paperclip) — The open-source app everyone uses to manage agents at work — `★123k` · `TypeScript` · `MIT` · `#acpx` `#agent-orchestration` `#agent-skills`
- [Career Ops](https://github.com/career-ops-hq/career-ops) — Open-source AI job search agent and job finder with a shared map of who's hiring: millions of job postings from tens of thousands of companies. Scores each job 1-5 against your CV, tailors an ATS-friendly resume and... — `★89.4k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agent` `#ai-job-search`
- [Cherry Studio](https://github.com/CherryHQ/cherry-studio) — Your AI workspace for models, agents, and productivity. — `★54.6k` · `TypeScript` · `AGPL-3.0` · `#agent-skills` `#agent-workspace` `#agentic-workspace`
- [Book To Skill](https://github.com/virgiliojr94/book-to-skill) — Turn books and documents into structured, on-demand Agent Skills — ready to study, reference, and apply knowledge across AI agents. — `★40.6k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#book-to-skill`
- [cli](https://github.com/googleworkspace/cli) — Community CLI for Google Workspace APIs. — `★32.8k` · `Rust` · `Apache-2.0` · `#agent-skills` `#ai-agent` `#automation`
- [Khazix Skills](https://github.com/KKKKhazix/khazix-skills) — 数字生命卡兹克开源的 AI Skills 合集 \| agent-cast（多模型协作）、leader、storage-analyzer、aihot、neat-freak、hv-analysis、khazix-writer — Claude Code, Codex &amp; 40+ agents — `★24.2k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#claude`
- [theia](https://github.com/eclipse-theia/theia) — Eclipse Theia is an open-source platform for building custom IDEs and tools for browser and desktop. It includes Theia AI, the vendor-neutral AI harness platform, and powers the AI-native Theia IDE. — `★21.8k` · `TypeScript` · `EPL-2.0` · `#agent-skills` `#agentic-ai` `#ai`
- [cli](https://github.com/larksuite/cli) — The official Lark/飞书 CLI tool, maintained by the larksuite team — built for humans and AI Agents. Covers core business domains including Messenger, Docs, Base, Sheets, Calendar, Mail, Tasks, Meetings, and more, with... — `★18.4k` · `Go` · `MIT`
- [Claude Obsidian](https://github.com/AgriciDaniel/claude-obsidian) — Self-organizing AI second brain for Obsidian + Claude Code. Drop any source and Claude reads, links, and files it into one connected knowledge graph of plain Markdown you own. AI note-taking, personal knowledge... — `★17.2k` · `Python` · `MIT` · `#agent-skills` `#ai-note-taking` `#ai-second-brain`
- [genoffice](https://github.com/genspark-ai/genoffice) — Free, open-source AI Office suite: Docs, Sheets, Slides, PDF, Markdown and HTML editors with a built-in AI agent, plus a \`genoffice\` CLI and agent skill so Claude Code, Codex and Cursor can create and edit real... — `★15.4k` · `TypeScript` · `Apache-2.0` · `#ai` `#ai-agent` `#claude-code`
- [Dashi Ppt Skill](https://github.com/chuspeeism/dashi-ppt-skill) — An AI-agent skill that generates browser-editable presentations from multiple visual themes, exportable to HTML, PDF, and PPTX. — `★11.9k` · `JavaScript` · `AGPL-3.0` · `#agent-skill` `#ai-agent` `#ai-ppt`
- [hive](https://github.com/aden-hive/hive) — Multi-Agent Harness for Production AI — `★11.2k` · `Python` · `Apache-2.0` · `#agent` `#agent-framework` `#agent-skills`
- [Codex Ppt Skill](https://github.com/ningzimu/codex-ppt-skill) — GPT-Image-2 PPT Generator Skill for Creating Image-Based PowerPoint Presentations in Codex and Other Skill-Compatible Agents — `★8.6k` · `Python` · `MIT` · `#agent-skills` `#ai-ppt` `#claude-code`
- [refly](https://github.com/refly-ai/refly) — The first open-source agent skills builder. Define skills by vibe workflow, run on Claude Code, Cursor, Codex &amp; more. Build Clawdbot · APIs for Lovable · Bots for Slack &amp; Lark/Feishu · Skills are infrastructure, not... — `★7.6k` · `TypeScript` · `#agent` `#agent-skills` `#automation`

### Cursor Rules, Copilot Instructions & AGENTS.md

- [ponytail](https://github.com/DietrichGebert/ponytail) — Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote. — `★216k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agents` `#claude`
- [GitHub Awesome Copilot](https://github.com/github/awesome-copilot) — Community-contributed instructions, custom agents, skills, and configurations for GitHub Copilot workflows. — `★42.3k` · `JavaScript` · `MIT` · `#copilot` `#instructions` `#skills`
- [Nuwa Skill](https://github.com/alchaincyf/nuwa-skill) — 你想蒸馏的下一个员工，何必是同事。蒸馏任何人的思维方式——心智模型、决策启发式、表达DNA。Distill how anyone thinks. — `★40.8k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#claude-code`
- [Claude Skills](https://github.com/alirezarezvani/claude-skills) — 410 Claude Code skills &amp; agent skills &amp; plugins (120+ Agents, custom commands, 410+ skills, customizable references, scripts)for Claude Code, Codex, Gemini CLI, Cursor, and 8 more coding agents — engineering,... — `★31.4k` · `Python` · `MIT` · `#agent-plugins` `#agent-skills` `#agentic-ai`
- [distilly](https://github.com/titanwings/distilly) — Distilly — Distill how they think into reusable Skills for any Agent or Bot. Formerly Colleague Skill（原同事 Skill）. — `★27.2k` · `Python` · `MIT` · `#agent-skills` `#agentic-ai` `#ai-agent`
- [eigent](https://github.com/eigent-ai/eigent) — Eigent Desktop: The Open-Source and Free Alternative to Claude Cowork — `★16k` · `TypeScript` · `Apache-2.0` · `#agent-framework` `#agent-skills` `#agentic-ai`
- [Zhangxuefeng Skill](https://github.com/alchaincyf/zhangxuefeng-skill) — 张雪峰.skill — 张雪峰的认知操作系统。高考志愿/考研/职业规划的实战思维框架。由女娲.skill生成。 — `★10.9k` · `MIT` · `#agent-skills` `#career-planning` `#claude-code`
- [Skills Manager](https://github.com/xingkongliang/skills-manager) — A lightweight desktop app to manage, sync, and organize AI agent skills across 50+ coding tools — Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more. — `★8.2k` · `Rust` · `MIT`
- [gepa](https://github.com/gepa-ai/gepa) — Optimize prompts, code, and more with AI-powered Reflective Optimization — `★7.9k` · `Jupyter Notebook` · `MIT` · `#agent-skills` `#coding-agent` `#discovery`
- [Agent Skills](https://github.com/tech-leads-club/agent-skills) — The secure, validated skill registry for professional AI coding agents. Extend Antigravity, Claude Code, Cursor, Copilot and more with absolute confidence. — `★7.3k` · `TypeScript` · `#agent` `#ai` `#antigravity`
- [Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge) — Agent Skill for generating 2D sprite sheets and map, transparent PNG frames, and animated GIFs from prompts. — `★6.9k` · `Python` · `MIT` · `#agent-skills` `#antigravity` `#claude-code`

### Other AI Agent Skills

- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — Five installable SKILL.md skills and .claude-plugin marketplace for multilingual medical Q&amp;A, lab reference units, WHO Asia-Pacific nutrition, and zero-auth Remote MCP (https://healthvietnam.com/mcp). — `★6` · `CC-BY-4.0` · `#agent-skills` `#claude-skills` `#health`
- [ReMynd](https://remyndai.com/) — ReMynd is a macOS desktop app that gives your computer local photographic memory for you and your AI agents. It captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

---

## 🏷️ Listed Badge (`Verified Partner` Featured Upgrade)

If your project is listed in this directory, add this optional badge to your `README.md` or homepage and comment `/verify-badge` on your merged Issue/PR (or wait for the weekly health check). Verified partners are automatically promoted to the **⭐ Featured & Verified** section at the top of this README and [buttercannfly.github.io/awesome/ai-skills/](https://buttercannfly.github.io/awesome/ai-skills/):

[![Listed in Awesome AI Skills](https://img.shields.io/badge/Listed_in-Awesome_AI_Skills-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/ai-skills/)

```markdown
[![Listed in Awesome AI Skills](https://img.shields.io/badge/Listed_in-Awesome_AI_Skills-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/ai-skills/)
```

---

## 🔗 Related Directories

Independent companion indexes for adjacent categories (browse or star only if useful):

| Repository | Focus | Index |
| --- | --- | --- |
| [awesome-claude-code](https://github.com/buttercannfly/awesome-claude-code) | Claude Code Skills, Subagents, Hooks &amp; Plugins | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-claude-code/main/index.json) |
| [awesome-mcp-servers](https://github.com/buttercannfly/awesome-mcp-servers) | MCP Servers, Clients, Gateways &amp; SDKs | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-mcp-servers/main/index.json) |
| [awesome-ai-agents](https://github.com/buttercannfly/awesome-ai-agents) | Autonomous Agents, Browser Agents &amp; Multi-Agent Frameworks | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-agents/main/index.json) |
| [awesome-ai-devtools](https://github.com/buttercannfly/awesome-ai-devtools) | CLI Coding Agents, Cross-IDE Skills, SDKs &amp; Local Infra | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-devtools/main/index.json) |

---

_Auto-generated from [`entries/`](./entries) by [`scripts/render.mjs`](./scripts/render.mjs) · Total entries: **133** · Updated: 2026-12-21_
