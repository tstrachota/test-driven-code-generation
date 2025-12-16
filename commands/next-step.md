---
description: Executes the next step in the development plan from ai_plan.md
---

Look into the TODO list in the ai_plan.md file in the root of the project.
Finished tasks start with "+", unfinished tasks start with "-".

Choose the first unfinished sub-task (on the deepest level) and execute it following these rules:

**For grouped implementation tasks (spec skeleton → spec implementation → code implementation):**
- Execute all three steps (spec skeleton, spec implementation, and code implementation) in one go
- After completing each individual step, create TWO commits:
  1. First commit: The code changes for that step (spec or implementation files)
  2. Second commit: Update ai_plan.md to mark that step as complete
- This creates 6 commits total for the three-step sequence, allowing rollback to any intermediate state

**For other tasks:**
- Sub-tasks in research tasks can be completed all in one step
- Other implementation sub-tasks should be executed one by one with their commits

Read ahead the next sub-tasks to understand the context, but do not execute them beyond the current group.


## Before you start

If the ai_plan.md contains changes from the last run, read the uncommited changes to understand what was the previous sub-task
and commit the ai_plan.md file (only this one file in the commit!) with a message "AI plan: completed '<last task name>'".

## Details about how tasks should be executed

### Research
When the task involves some research, place the findings in a new section "Implementation details" in the ai_plan.md file.

Commit changes in ai_plan.md (only this one file in the commit!) with a message "AI plan: completed '<last task name>'".

### Coding
Do not store details to the ai_plan.md file, unless they aren't understandable from code or comments, just implement the task.
Execute subtasks one by one and stop after each one to wait for the next command.

Do not commit changes in ai_plan.md.

#### Spec skeleton
Find an appropriate file where you will place the specs. If no appropriate file exists, create a new one.
Do not create any implementation code, lets, before blocks or mocks. 
Only create the skeleton of the specs with empty blocks and empty "it" definitions.

Commit changes in the edited files with a message "<task name> - spec skeleton".

#### Fill/implementat specs
Implement the specs. Run the specs and make sure they all fail when they should.
It's fine when they fail because the functionality is not yet implemented.

Commit changes in the edited files with a message "<task name> - filled specs".

#### Code implementation
Implementing new functionality according to specs in a TDD manner.

Implement appropriate functionality to make the specs pass. Run the relevant specs and make sure they pass.
If the function you're implementing already exists, check if it contains any comments about how it should be implemented.

Commit changes in the edited files with a message "<task name> - implementation".

## Other useful hints
- When asked to delete specs and there are no specs left after the deletion, delete the whole spec file.
- When you need to just replace a method with another, you can skip planning it in a separate sub-task and do it directly in the parent task.

## Before you finish

Always replace the "-" with "+" in the ai_plan.md file when you finish the task.
When all subtasks are done, replace the "-" with "+" in the parent task as well.

When you finish the last task in the ai_plan.md file, commit it with a message "AI plan: all tasks completed".

Write just a brief summary of the changes you made or actions you took in the chat.
