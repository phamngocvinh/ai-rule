---
trigger: model_decision
description: Required when using /plan, creating/syncing plan files, or completing a plan's implementation (write plans in English, use incrementing plans/<N>_<plan_name>.md naming, and archive completed plans to plans/done/).
---

# Plan Lifecycle

- **Location & Language:** In `/plan` mode, always create/sync a `.md` plan in root `plans/` (alongside any required artifact). Write all plan content in **English** for optimal AI comprehension.
- **Incrementing Naming:** Name new plans `plans/<N>_<plan_name>.md` (e.g., `1_auth_flow.md`). Check existing `<N>_*.md` files across both `plans/` and `plans/done/` and use `max(N) + 1` (start at `1` if none exist). Keep existing filenames/numbers when updating an existing plan.
- **Archive on Completion:** Immediately after completing the full implementation of a plan, mark any remaining task statuses/checkboxes inside the plan file as completed (if present) and move it to `plans/done/<N>_<plan_name>.md` (creating `plans/done/` if it does not exist).
