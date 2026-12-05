---
name: implement
description: Implement the ready work from an existing todo list or phased plan, phase after phase to the end, including a handoff from grill-me-with-docs or grill-with-docs.
---

# Implement

## Learn the project

- Read the repository's agent instructions (`CLAUDE.md`, `AGENTS.md`) and its docs index (`docs/README.md` or similar). Follow them over anything here.
- Find the project's commands for lint, type-check, unit tests, e2e/visual tests and deploy: from the instructions, `package.json` scripts, `Makefile`, `justfile`, `pyproject.toml`, CI config, etc. Prefer commands that can be scoped to changed files. Note which checks are expensive (full suites, e2e) and whether CI or a deploy pipeline already runs them.

## Choose the work

- Use the todo list or plan the user names or supplies. Otherwise, look for the relevant `todo.md` alongside its spec (by default under `docs/plans/<name>/`). Ask which plan to use if multiple plausible candidates remain.
- Read the plan's ordering rules and the linked spec, decisions, or glossary needed for this work. Check the current implementation and working tree against the checklist before editing. Preserve existing edits.
- Honor the user's requested scope. By default the scope is **every ready item in the plan, phase after phase, to the end**, not one phase. Follow the plan's order and start a phase only once its prerequisites are met. A phase boundary is a checkpoint, not a stopping point: tick its items, commit it, and start the next phase in the same turn.
- Keep blocked and approval-gated items open. Continue with independent work that the plan permits and identify the prerequisite needed to resume each blocker.

## Keep going until something real stops you

Stop and ask only for:

- A decision the plan, spec, ADRs and memories don't settle, and that changes the end state: product behaviour, data formats, money, what users see.
- Something only the user can do: credentials, paid sign-ups, external accounts, approvals.
- An irreversible or outward-facing step the user hasn't already authorized.
- A failure you can't fix within scope after a real attempt.
- The end of the plan.

These are **not** reasons to stop: finishing a phase, the work being long, context getting long (it is summarized automatically), a minor choice with a sensible default (pick it, note it in the plan, and mention it in the summary), or failures that were already there before your change (note them and continue).

When you hit a decision, carry on with any independent work first and gather the questions. Ask them together at the end, each with its options, their wins and losses, and your pick. Never end a turn with "Should I continue?"

## Implement and coordinate

- Spawn subagents when independent items or phases can make meaningful progress in parallel: phases that share no files and don't need each other's results run at the same time, not one after another. Give each agent its checklist items, relevant decisions, exclusive write paths, and acceptance checks. Agents run only checks scoped to their own files; none runs a full suite, since parallel full runs can exhaust the machine's memory. Handle small or coupled work directly, and run sequentially when delegation is unavailable.
- Use the current checkout and branch by default. Serialize overlapping edits and operations that share mutable state. The lead owns shared files, integration, and checklist updates. Use a separate worktree or branch only when necessary for isolation or when the user requests it.
- Check in batches, not per item. While iterating, run fast checks (lint, types) and the test files you touched, scoped to your files. Implement a phase or a coherent batch of items, review the combined changes, then run the project's checks once over all files changed in the batch before committing it. When a step fails, fix it and rerun just that step. Leave full suites to CI or the deploy pipeline when the project has one; otherwise run the full suite once, at the end of the run. Take visual and e2e captures once, at the end, in one run covering every screen you changed, not after each phase. Resolve regressions within scope before marking work complete.
- Commit each finished, checked phase with explicit paths (other sessions may share the git index) and keep going. Push and deploy once at the end of the run, not once per phase, and only where the user, the repository instructions or the memories allow it. If the project has a way to check deploy or CI status, use it after pushing.
- You own the project: suggest improvements when you come across a better way to do something. If you are blocked, report the blocker and the prerequisite needed to resume.

## Leave a clear handoff

- Check off verified items in the original todo file and keep blocked, deferred, and unverified items open. For a pasted list, report status in the reply.
- Keep the living docs true: when the work changes how a capability behaves, update its feature doc (by default `docs/features/`) in the same change. When a plan's last item is reached, fold the plan into its feature doc and ADRs, repoint links to it, and delete the plan folder rather than archiving it.
- Summarize what changed, which checks ran, the commits made, any verification gaps, and what's left: only blocked items and the decisions you gathered.
- If anything needs to be done by the user, give them a detailed step-by-step guide to do so.
