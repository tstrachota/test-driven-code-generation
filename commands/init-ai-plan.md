---
description: Initialize a new ai_plan.md file with a problem description or Linear ticket
argument-hint: [problem description or linear_ticket_url]
---

Create a new `ai_plan.md` file in the root of the project.

If a Linear ticket URL is provided:
- Fetch the ticket details (title, description, comments)
- Use the ticket title and description as the basis for the plan
- Include a link to the Linear ticket below the title

If a plain text description is provided:
- Use it as the title and description

If no argument is given, ask for it in the chat before creating the file.

The file should have the following structure:
```
# Title

[Link to Linear ticket if applicable]

## Description

## TODO

## Implementation details
```

Leave the TODO and Implementation details sections empty for now.

## Before you finish

Commit changes in ai_plan.md (only this one file in the commit!) with a message "AI plan: init".
