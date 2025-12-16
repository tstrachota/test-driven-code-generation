---
description: Design the solution for the problem described in ai_plan.md
mode: plan
---

Read the Description section from the existing `ai_plan.md` file and design the best solution through an interactive process.

## Process

1. **Understand the problem**: Read the description and any existing implementation details
2. **Explore the codebase**: Search for relevant files, classes, methods, and patterns
3. **Ask clarifying questions**: Before proposing solutions, ask about:
   - Unclear requirements or edge cases
   - Preferred approaches or constraints
   - Integration points or dependencies
   - Any specific concerns or priorities
4. **Compare approaches**: If multiple valid solutions exist:
   - Present each option clearly
   - List pros and cons for each
   - Recommend the best approach with reasoning
   - Let the user choose
5. **Iterate**: Continue the conversation until the user confirms the design
6. **Document everything**: Update the "Implementation details" section with:
   - Design decisions and reasoning
   - Files that need to be modified (with line numbers for refactoring/changes)
   - Key methods/classes involved
   - Integration points
   - Any findings from codebase exploration
   - Chosen approach and why

## Important Notes

- This is an **interactive command** - expect conversation in the console
- Do NOT create the TODO list (that's what `/t:plan-tasks` does)
- For refactoring/renaming tasks, list all files and specific line numbers where changes are needed
- Explore the codebase thoroughly before suggesting solutions
- Always ask questions before making assumptions
- Update `ai_plan.md` continuously as you learn more

## When design is finalized

After the user confirms the design is complete, commit the updated ai_plan.md with message "AI plan: solution designed".
