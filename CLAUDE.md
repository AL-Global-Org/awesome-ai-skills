# CLAUDE.md — Submission Guide (`ai-awesome/v1.1`)

`buttercannfly/awesome-ai-skills` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, duplicate & anti-fluff checks) followed by a community Star anti-spam gate before auto-merging.

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-ai-skills \
  --title "[Submit] <Project Name>" \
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

If quality checks pass and CI replies `star_required`, star `buttercannfly/awesome-ai-skills` and comment `/recheck` on the Issue or PR.
Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
