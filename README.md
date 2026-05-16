# scaffold-spec

A [Claude Code](https://claude.com/claude-code) skill that turns an unstructured idea into three production-grade spec documents — before you write a single line of implementation.

Run it at project genesis. It runs an indefinite clarification loop, then spawns three parallel subagents that write your `./spec/` folder in one shot.

## What it produces

| File | Purpose |
|---|---|
| `./spec/project_overview.md` | ~5-page narrative spec, no tech, 8 sections (one-liner, problem, solution, users & journeys, capabilities, boundaries, success criteria, voice & tone) |
| `./spec/user_flow.md` | Mermaid flow graph (auto-split when >30 screens) + complete page hierarchy with all UI states + per-page descriptions |
| `./spec/design_prompts.md` | Copy-paste-ready text for [Claude Design](https://claude.ai/design)'s design system creation form — 2 fields, with granular per-page directives |

## When to use it

Run **before** any planning or implementation skill — `/plan-ceo-review`, `/plan-eng-review`, `/office-hours`, `/design-consultation`, etc.

Running planning skills without these artifacts means working from your head instead of a written spec, and downstream skills will keep re-asking the same scoping questions this one nails down once.

## Installation

```bash
git clone https://github.com/MichaelTheMay/claude-scaffold-spec ~/.claude/skills/scaffold-spec
```

That's it. Claude Code auto-discovers skills in `~/.claude/skills/`. Verify with `/scaffold-spec` showing up in the slash-command list.

## Usage

```bash
cd ~/Dev/your-new-project
# Then in Claude Code:
/scaffold-spec
```

The skill will:

1. Check `./spec/` for existing artifacts (overwrite or abort if present)
2. Ask you to dump everything you have — links, screenshots, half-thoughts, voice notes welcome
3. Run an **indefinite clarification loop**, asking ONE question at a time, tracking coverage across 15 dimensions (problem, persona, voice, surfaces, screens, states, palette, etc.)
4. When you type **`ship`** (or `done`, `go`, `lgtm`, `ready`, `generate`) → lock decisions and spawn three parallel subagents
5. Each subagent writes one file. They share a single **Locked Decisions** block so page names never drift between the user flow and design prompts.

## The 15 dimensions

The clarification loop systematically covers:

1. Problem clarity (who, status quo, why now)
2. Solution thesis (unique angle, why 10x)
3. Primary persona(s)
4. Anti-personas
5. Top user journeys
6. Capability list + priority tiers
7. v1 boundaries (in / out of scope)
8. Success criteria
9. Voice & tone (adjectives + anti-examples + anchor brands)
10. Visual mood
11. Surfaces (web / mobile / kiosk / etc.)
12. Screen enumeration (every page + every modal)
13. Screen states (loading / empty / typing / submitting / success / error / etc.)
14. Color & typography (proposed inline based on voice, you pick)
15. Per-page design intent

## Architecture: shared lock, parallel write

After the ship signal, the skill compiles one **Locked Decisions** block in memory: project name, one-liner, palette, typography, voice anchors, canonical page list, mermaid-split decision.

That block is passed verbatim to three subagents that run concurrently:

- **Agent A** → `project_overview.md`
- **Agent B** → `user_flow.md`
- **Agent C** → `design_prompts.md`

Because every agent reads the same locked page list, the user-flow page names and the design-prompts per-page blocks stay byte-identical. No serial read-back, no drift, ~3x faster than sequential generation.

After generation, a verification pass checks for: missing files, leaked HTML comments, unfilled `{placeholder}` syntax, and page-name parity between flow §2 and design §5.

## Output format conventions

- **project_overview.md** — 8 sections, ~5 rendered pages, zero technical implementation detail
- **user_flow.md** — Mermaid `graph TD`/`graph LR`, single graph if ≤30 screens else master + per-area zooms, modals as first-class entries in the hierarchy
- **design_prompts.md** — Field 1 (one-line product blurb), Field 2 (foundations, components, voice, accessibility, then one self-contained block per page including layout/hierarchy/density/state design)

## Dry-run before trusting it

```bash
mkdir -p /tmp/scaffold-spec-test && cd /tmp/scaffold-spec-test
# In Claude Code:
# /scaffold-spec
# Use a fake idea. Ship after 3 questions. Inspect ./spec/.
```

Look for: missing sections, drifted page names between user_flow.md and design_prompts.md, Mermaid that doesn't render, length way off the 5-page target.

## Compatibility

Requires Claude Code with `Skill`, `Agent`, `AskUserQuestion`, `Bash`, `Read`, `Write`, `Edit` tools enabled. Tested on Linux and macOS.

## License

MIT — see `LICENSE`.

## Contributing

Issues and PRs welcome. If you fork the templates to match your team's spec style, share what changed — the four sections that drive downstream value most (problem clarity, voice & tone, screen enumeration, locked palette) are where most teams will want to swap defaults.
