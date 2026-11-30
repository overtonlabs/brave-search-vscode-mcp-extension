---
title: Replace commit-commands references with a plain git commit
machine: any
created: 2026-11-30
from: CORE
---
## Goal
No live skill in `~/dev/brave-search-vscode-mcp-extension` sends a commit to the `commit-commands` plugin, which is no longer installed on CORE or
in the shared settings baseline.

## Where things stand
Nothing in this repo has been changed. The lines to change, found with the `git grep` in step 2:

- `~/dev/brave-search-vscode-mcp-extension/.claude/skills/release-coordinator/SKILL.md`

## Decisions already made
Steve, 2026-11-30: unused plugins leave the global list and a repo enables what it uses. The small-commit exception
these skills describe stays, when it applies and what it requires; only the command it names changes.

## Steps
1. In each line, replace `commit-commands:commit` (as a skill to use) with a plain `git commit` that follows the
   repo's message conventions and the global trailer. Change nothing else in the passage. Verify: the passage still says
   when the exception applies.
2. Verify: `git -C ~/dev/brave-search-vscode-mcp-extension grep -n "commit-commands" -- .claude CLAUDE.md` prints nothing.
3. Record the work through this repo's commit path, and delete this file in that same commit. No review is needed: it
   is a task.

## Watch out for
- The rename, review-by-scope and cache-pin handoffs here may touch the same files. Doing them in one sitting is fine,
  in any order.
