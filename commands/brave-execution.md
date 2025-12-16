---
description: Executes ALL remaining steps in the development plan from ai_plan.md in one session
---

Look into the TODO list in the ai_plan.md file in the root of the project.
Finished tasks start with "+", unfinished tasks start with "-".

**BRAVE MODE**: Execute ALL unfinished sub-tasks (on the deepest level) continuously until the plan is complete.

## Commit Rules (CRITICAL)

**IMPORTANT**: Keep ai_plan.md commits SEPARATE from code commits. Never mix them.

For each task, follow this commit pattern:

**For grouped implementation tasks (spec skeleton → spec implementation → code implementation):**
- Execute all three steps in sequence
- After completing each individual step, create TWO commits:
  1. First commit: The code changes for that step (spec or implementation files) - message: `<task name> - spec skeleton/filled specs/implementation`
  2. Second commit: ONLY ai_plan.md with the step marked complete - message: `AI plan: completed '<step name>'`
- This creates 6 commits total for the three-step sequence

**For research tasks:**
- Complete all sub-tasks, placing findings in "Implementation details" section in ai_plan.md
- Commit ai_plan.md alone with message: `AI plan: completed '<task name>'`

**For other implementation tasks:**
- First commit: Code changes only - message: `<task name> - implementation`
- Second commit: ONLY ai_plan.md update - message: `AI plan: completed '<task name>'`

## Before you start

If the ai_plan.md contains uncommitted changes from a previous run:
1. Read the uncommitted changes to understand what was the previous sub-task
2. Commit ONLY ai_plan.md with message: `AI plan: completed '<last task name>'`

## Execution Loop

Repeat until all tasks are complete:
1. Identify the first unfinished sub-task (deepest level)
2. Execute it following the rules below
3. Create the appropriate commits (code first, then ai_plan.md separately)
4. Mark the task as complete in ai_plan.md (change "-" to "+")
5. If all subtasks of a parent are done, mark the parent complete too
6. Move to the next unfinished task

## Task Execution Details

### Research
Place findings in "Implementation details" section in ai_plan.md.
Commit ai_plan.md alone with message: `AI plan: completed '<task name>'`

### Coding
Do not store details in ai_plan.md unless they aren't understandable from code or comments.

#### Spec skeleton
Find an appropriate file for the specs. If none exists, create one.
Do not create implementation code, lets, before blocks or mocks.
Only create the skeleton with empty blocks and empty "it" definitions.
Commit code changes with message: `<task name> - spec skeleton`

#### Fill/implement specs
Implement the specs. Run them and ensure they fail as expected (because functionality isn't implemented yet).
Commit code changes with message: `<task name> - filled specs`

#### Code implementation
Implement functionality in TDD manner to make specs pass.
If the function already exists, check for comments about implementation.
Run specs to verify they pass.
Commit code changes with message: `<task name> - implementation`

## Other useful hints
- When deleting specs and none remain, delete the whole spec file
- When replacing a method with another, do it directly without a separate sub-task

## Completion

When you finish the LAST task in ai_plan.md:
1. Commit ai_plan.md with message: `AI plan: all tasks completed`

Write a brief summary of ALL changes made during this brave execution session.
