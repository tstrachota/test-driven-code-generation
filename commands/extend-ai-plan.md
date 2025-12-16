---
description: Plan tasks necessary to expand a feature, change the functionality or the fix of a bug described in ai_plan.md
argument-hint: [description of the requested changes]
mode: plan
---

Read the file ai_plan.md, understand the description and what has been implemented so far.
Read the argument describing the requested changes.

Based on that information, create a detailed plan of the tasks needed to implement the feature or fix the bug and add new items to the TODO list in ai_plan.md.
Do not edit finished steps. Just add new TODO items.
Add new findings to the "Implementation details" section if necessary. You can also delete parts of this section that are no longer relevant.

The TODO list will be a bullet list of nested tasks. Use "-" for the bullet points. We'll replace it with "+" for finished tasks later.
If the step involves coding, always break it to 3 sub-tasks: spec skeleton, spec implementation, code implementation.
If the requirements change, plan the necessary changes in the existing specs and then add a task for the implementation.

Do not overcomplicate the plan. If a task can be done in one step, do not break it down further.

## Before you finish

Commit changes in ai_plan.md (only this one file in the commit!) with a message "AI plan: updated".
You can add details about the changes in the commit description.
