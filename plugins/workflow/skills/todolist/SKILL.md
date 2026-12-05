---
name: todolist
description: Helps user plan a feature and create a todo list for it.
---

# Planning

## 0. Learn the project's conventions

Before asking anything, read the repository's agent instructions (`CLAUDE.md`, `AGENTS.md`), its docs index (`docs/README.md` or similar) and any existing plans. If the project already has a place and format for specs, plans, feature docs or ADRs, use it. Otherwise use these defaults:

- Plans (temporary): `docs/plans/<name>/spec.md` and `docs/plans/<name>/todo.md`
- Living feature docs: `docs/features/<capability>.md`
- Architecture decisions: `docs/adr/`

## 1. Spec

Ask the user questions to develop a thorough, step-by-step spec for this idea. Each question builds on the previous answers; the end goal is a detailed specification the user can hand to an agent. Work iteratively and dig into every relevant detail. With every question give a clear recommendation, its wins and losses, and a clear winner. Prefer the harder but fast and efficient option over the easy and slow one.

When finished, save the spec in the plan folder (`spec.md`), including schemas and diagrams where they help.

## 2. Todo list

Draft a detailed, step-by-step blueprint for building the feature. Once the plan is solid, break it into phases that build on each other. Then go another round and break the phases into small steps. Review the result: each step should be small enough to implement safely, but big enough to move the feature forward. Mark which phases are independent (share no files, don't need each other's results) so they can run in parallel.

When finished, save the todos in the plan folder (`todo.md`). Its last item is always: fold the result into the living feature doc (and an ADR only for an architecture decision), repoint links to the plan, move still-wanted open items to another plan or a backlog, then delete the plan folder.
