---
runbook: true
repo: claude-code-skills
status: shipped
type: tool
updated: 2026-12-01
health: unknown
deploy: not deployed
next: review runbook
owner: personal
verdict: keep
---

# claude-code-skills — Runbook

## Purpose

`claude-code-skills` is a curated, publicly released collection of production Claude Code skills extracted from a larger private collection. It packages reusable operating judgment for product planning, verification and shipping, dependency hygiene, local-model offload, Cloudflare work, architecture patterns, and project-specific development workflows.

Each skill is a directory centered on `SKILL.md`, with optional deterministic scripts and reference material. Claude Code loads a skill on demand when a user invokes it or when a task matches its description.

## Stack

- Markdown skill definitions in `SKILL.md` files.
- Optional `scripts/` and `references/` directories.
- Claude Code as the documented skill runtime.
- MIT license, as stated in the README.

## Where it runs

No service host or deployment environment is documented. The README installs selected skills into the local Claude Code user skills directory:

```text
~/.claude/skills/
```

## Run / deploy

There is no documented deployment. Clone the repository and install a selected skill locally:

```bash
git clone https://github.com/qvidal01/claude-code-skills.git
cp -R claude-code-skills/<skill-name> ~/.claude/skills/<skill-name>
```

The README also permits cloning the whole repository and symlinking selected skill directories, but does not provide a symlink command.

## Health & recovery

Health is unknown. The repository documents no automated health check, CI gate, runtime status endpoint, or recovery procedure.

For a missing or damaged local copy, restore the selected skill from a clean repository checkout:

```bash
cp -R claude-code-skills/<skill-name> ~/.claude/skills/<skill-name>
```

## Current status

The collection is shipped: the README describes production, battle-tested skills scrubbed for public release. The two commits in the available 30-commit history are the initial public release on 2026-07-02 and the first runbook on 2026-07-16. No later development, TODO, `NEXT_SESSION`, deployment target, or Odoo project is documented in the permitted repository sources.

Verdict reason: Keep the released, reusable skill collection; it remains installable and documents workflows not otherwise represented in this repository.

## Links

- [README](../README.md)
- [License](../LICENSE)
- [Documented clone source](https://github.com/qvidal01/claude-code-skills.git)
