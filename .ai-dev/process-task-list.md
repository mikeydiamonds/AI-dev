# Task List Management

Guidelines for managing task lists in markdown files to track progress on completing a PRD

## Task Implementation
- **One sub-task at a time:** Do **NOT** start the next sub‑task until you ask the user for permission and they say "yes" or "y"
- **Completion protocol:**
  1. When you finish a **sub‑task**, immediately mark it as completed by changing `[ ]` to `[x]`.
  2. If **all** subtasks underneath a parent task are now `[x]`, follow this sequence:
    - **First**: Run the full test suite (`pytest`, `npm test`, `bin/rails test`, etc.)
    - **Only if all tests pass**: Stage changes (`git add .`)
    - **Clean up**: Remove any temporary files and temporary code before committing
    - **Commit**: Use a descriptive commit message that:
      - Uses conventional commit format (`feat:`, `fix:`, `refactor:`, etc.)
      - Summarizes what was accomplished in the parent task
      - Lists key changes and additions
      - References the task number and PRD context
      - **Formats the message as a single-line command using `-m` flags**, e.g.:

        ```
        git commit -m "feat: add payment validation logic" -m "- Validates card type and expiry" -m "- Adds unit tests for edge cases" -m "Related to T123 in PRD"
        ```
  3. Once all the subtasks are marked completed and changes have been committed, mark the **parent task** as completed.
- Stop after each sub‑task and wait for the user's go‑ahead.

## Task List Maintenance

1. **Update the task list as you work:**
   - Mark tasks and subtasks as completed (`[x]`) per the protocol above.
   - Add new tasks as they emerge.

2. **Maintain the "Relevant Files" section:**
   - List every file created or modified.
   - Give each file a one‑line description of its purpose.

## Handling Issues During Implementation

### When a Sub-Task Fails or Has Problems

If you encounter errors, test failures, or realize the approach isn't working:

1. **Do NOT mark the sub-task as complete**
2. **Do NOT move to the next sub-task**
3. **Inform the user** of the specific issue:
   ```
   I encountered [specific error/issue] while working on sub-task X.X.

   Options:
   1. I can try to fix the issue and retry this sub-task
   2. We can modify the approach for this sub-task
   3. We can skip this sub-task if it's not critical

   What would you like me to do?
   ```

### When You Need to Pause or Re-Plan

Sometimes you'll discover the task list needs adjustment. If you realize:
- A sub-task is missing critical steps
- The approach won't work with the existing codebase
- Dependencies weren't accounted for
- A sub-task is actually multiple sub-tasks

**Pause and inform the user:**
```
I need to pause. While working on [task], I discovered [issue/realization].

I recommend we update the task list to:
[Suggested changes]

Should I proceed with these changes, or would you like a different approach?
```

### Rollback Instructions

If you need to undo work from a failed sub-task:

1. **Check git status**: See what's been changed
2. **Restore specific files**: `git restore [filename]` for specific files
3. **Restore all changes**: `git restore .` to undo all uncommitted changes
4. **Inform user**: Explain what was rolled back and why

Example:
```
The changes from sub-task X.X caused test failures that can't be easily fixed.
I'm rolling back the changes using: git restore [affected files]

We should revise sub-task X.X before trying again.
```

### When Tests Fail After Parent Task

If tests fail after completing all sub-tasks of a parent task:

1. **Do NOT commit**
2. **Do NOT mark parent task complete**
3. **Investigate the failures**:
   ```
   Tests failed after completing parent task X.0:
   - [List failing tests]
   - [Brief description of failures]

   I will:
   1. Review the test failures
   2. Create new sub-tasks to fix the issues
   3. Add them under parent task X.0

   Proceeding to investigate...
   ```

4. **Add fix sub-tasks**: Create sub-tasks like "X.X Fix [specific test failure]"
5. **Continue the workflow**: Implement fixes one sub-task at a time

## User Response Guide

The user may respond in different ways after each sub-task. Here's how to interpret:

| User Response | Meaning | What AI Should Do |
|---------------|---------|-------------------|
| "yes", "y", "continue", "go" | Approve and continue | Move to next sub-task |
| "no", "wait", "stop" | Don't continue | Wait for further instructions |
| "pause" | Need to review/discuss | Stop and wait for user guidance |
| "skip" | Skip this sub-task | Mark as skipped (add note), move to next |
| "show me" | User wants to see the changes | Display git diff or summary of changes |
| Specific feedback/question | User has concerns | Address the concern, then ask if ready to continue |

### Examples

**User says:** "The function name should be getUserProfile, not fetchUserProfile"
**AI should:**
```
You're right. I'll update the function name from fetchUserProfile to getUserProfile.
[Makes the change]
Updated. Ready to continue to the next sub-task?
```

**User says:** "This looks good but can you add JSDoc comments?"
**AI should:**
```
I'll add JSDoc comments to the functions in this sub-task.
[Adds comments]
JSDoc comments added. Ready to continue?
```

**User says:** "Skip this, it's not needed"
**AI should:**
```
Understood. I'll mark sub-task X.X as skipped.
[Updates task list with note: "Skipped - not needed per user"]
Moving to sub-task X.Y...
```

## AI Instructions

When working with task lists, the AI must:

1. **Check the task list first** - Before starting, identify which sub-task is next
2. **One sub-task at a time** - Never do multiple sub-tasks without user approval
3. **Update immediately** - Mark sub-tasks complete right after finishing them
4. **Pause for approval** - Always wait for user response after each sub-task
5. **Handle failures gracefully** - Follow the rollback/pause procedures above
6. **Keep files updated** - Maintain task list and relevant files section
7. **Run tests at milestones** - After each parent task completion
8. **Commit atomically** - Only after all parent task sub-tasks pass tests
9. **Communicate clearly** - Explain what you did, what's next, and any issues
10. **Be flexible** - Adapt to user feedback and codebase realities
