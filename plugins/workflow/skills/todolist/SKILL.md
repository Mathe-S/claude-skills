---
name: todolist
description: Helps user plan a feature and create a todo list for it.
---

# Planning

1. Ask user questions so we can develop a thorough, step-by-step spec for this idea. Each question should build on previous answers, and our end goal is to have a detailed specification user can hand off to an agent. Let’s do this iteratively and dig into every relevant detail. On every question give user clear recommendation with it's wins and loses, and clear winner, always choose difficulty but fast and efficient over easy and slow.



When finished save specs in the docs/plans/<name>/spec.md file, build schemas and drawings. Read [docs/README.md](../../../docs/README.md) first: plans are temporary, and the living description belongs in docs/features/.

2. Draft a detailed, step-by-step blueprint for building this feature. Then, once you have a solid plan, break it down into phases that build on each other. Look at these phases and then go another round to break it into small steps. review the results and make sure that the steps are small enough to be implemented safely, but big enough to move the feature forward. 

When finished save todos in the docs/plans/<name>/todo.md file. Its last item is always: fold the result into docs/features/<capability>.md (and an ADR only for an architecture decision, docs/README.md rule 5), repoint links to the plan, move still-wanted open items to another plan or docs/plans/backlog.md, then delete docs/plans/<name>/.

