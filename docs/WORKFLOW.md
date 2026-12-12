# NextTask · Scoped assignment and evidence of completion

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Module page](../README.md)

Proposed workflow. This repository contains documentation; it does not verify a running service, automation or production deployment.

![Scoped assignment and evidence of completion](../assets/workflow.en.svg)

## Steps

1. Confirm approved work, the corresponding project revision, scope and intended result.
2. Break the work into small steps with a suggested owner, dependencies, target date, and required evidence. A suggested owner is not an assignment.
3. Record an actual assignment only within the verified human role and scope. State who can change ownership or close the task.
4. Record progress, blockers and evidence against the exact task; return changed scope for review rather than silently editing the approved task.
5. Check the completion evidence and closing authority before marking the task closed. Preserve the earlier status and reason for any reopening.

## Stop condition

Do not assign anyone or close a task without current authority; missing evidence leaves the task open or ready for review.

## Proposed acceptance checks

- A suggested owner does not become assigned by generating a plan.
- A blocked dependency blocks the affected step, not unconnected work.
- A task cannot close without the required evidence and authority.

Reviewed source: [`main` README](https://github.com/human-centered-computing/nexttask/blob/dae7b518195c94454790fe46facc0f358c9cdb9a/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextTask).
