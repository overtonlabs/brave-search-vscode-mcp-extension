---
title: Pin the prompt-cache tier in every agent definition in this repo
machine: any
created: 2026-11-29
from: CORE
---
## Goal

Each of the 1 agent definitions under `~/dev/brave-search-vscode-mcp-extension/.claude/agents/` carries an explicit
`experimental.cacheTtl` pin: 0 on `5m` and 1 on `1h`, as the table below places them. Done when the
three checks in step 3 print the expected numbers.

## Where things stand

Nothing in this repo has been changed (inventory taken on CORE at `c45ce3c` on `main`).
The decision is requirement R8 and task T21 of `~/dev/sysadmin/docs/specs/2026-11-29-spec-driven-development-and-token-efficiency.md`,
and the measurement behind the placements is `~/dev/sysadmin/docs/research/2026-11-29-agent-cache-ttl-inventory.md`.

| Agent file | Model | Tier | Basis | Why |
| --- | --- | --- | --- | --- |
| `.claude/agents/release-coordinator.md` | sonnet | `1h` | judged | builds, tests or runs benchmarks |

## Decisions already made

Steve, 2026-11-29:

- **Every agent definition he owns hard-codes its cache tier.** The global `subagentPromptCacheTtl`
  setting is being removed from the settings baseline, because it outranks a per-agent pin.
- **Only two tiers exist, `5m` and `1h`.** Any other value is ignored. A 1-hour cache write costs 2
  times the input price and a 5-minute write 1.25 times.
- **The placement rule:** an agent that sends its requests back to back (reviewers, readers, planners,
  doc agents) goes on `5m`. An agent that waits more than 5 minutes on a build, a test suite, a deploy
  or a benchmark, or that a parent resumes later, goes on `1h`, because a lapsed cache is rewritten
  whole.
- **Every placement marked unsure is `1h`**, by Steve's ruling. Do not re-place one from a guess.
- **Nothing else in a definition changes:** not `model`, `effort`, `tools`, the description or the body.
- **No review by default.** This is task-sized, and the checks in step 3 are the gate.

## Steps

1. **See whether the pins will take effect yet.**
   ```bash
   grep -n "subagentPromptCacheTtl" ~/.claude/settings.json; claude --version
   ```
   A pin needs Claude Code 2.1.248 or later. If the grep prints a line, the global setting is still set on
   this machine and overrides every pin: the pins are still safe to add, they simply do nothing until the
   sysadmin spec's task T2 removes that line. Carry on either way.
   Verify: the version is 2.1.248 or later.
2. **Add the pin to each file in the table.** Start the change the way this repo's `CLAUDE.md` says changes
   start. In each file's frontmatter (between the two `---` lines), add these two lines with the tier from
   the table, the second indented by two spaces:
   ```yaml
   experimental:
     cacheTtl: 5m
   ```
   `cacheTtl` goes inside the `experimental` map, never at the top level. If a file already has an
   `experimental:` key, add `cacheTtl` under it. An unknown or misplaced key is ignored without any error,
   so the checks in step 3 are what prove the edit.
   Verify: `git diff --stat -- .claude/agents` shows two added lines per file and nothing removed.
3. **Check every definition carries the right pin.**
   ```bash
   cd ~/dev/brave-search-vscode-mcp-extension
   git grep -L "cacheTtl:" -- '.claude/agents/*.md' ':!.claude/agents/README.md'      # prints nothing
   git grep -l "^  cacheTtl: 5m" -- '.claude/agents/*.md' | wc -l                     # prints 0
   git grep -l "^  cacheTtl: 1h" -- '.claude/agents/*.md' | wc -l                     # prints 1
   ```
   Then confirm each `cacheTtl` line sits directly under an `experimental:` line inside the frontmatter:
   `git grep -B1 "^  cacheTtl:" -- '.claude/agents/*.md' | grep -c "experimental:"` prints 1.
   Verify: all four numbers match.
4. **Update any doc in this repo that lists its agents' pins** (an agents README, a pin table in
   `CLAUDE.md`), so it shows the cache tier beside model and effort. If none lists pins, add nothing.
   Verify: no doc in the repo states a pin that the definitions contradict.
5. **Record the work** through the `release-coordinator` skill, with a CHANGELOG entry, and delete this file in that same commit.
   Push as this repo's rules allow.

This is task-sized: one session, one commit.

## Watch out for

- **A definition added after this work needs a pin too.** Say so wherever this repo documents how to add
  an agent.
- **Never pass a cache tier, a model or an effort at dispatch** to make up for a missing pin: the
  definition is the place.
- **Whether an agent run from a Workflow honors its pin is not documented.** The sysadmin spec's task T3
  proves it from usage counters. Nothing here depends on the answer, but do not claim a saving for a
  workflow seat until that result is recorded.
- **Plugin and built-in agents cannot be pinned** and take the 5-minute default. Leave them alone.
- **This repo has a separate handoff for the plans-to-specs rename** where one applies. The two pieces
  of work touch the same agent files in different lines; do them in either order, each in its own commit.
