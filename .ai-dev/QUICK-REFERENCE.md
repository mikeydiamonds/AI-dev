# AI Dev Starter Kit - Quick Reference

## The 3-Phase Workflow

```
Phase 1: PRD     →  Phase 2: Tasks  →  Phase 3: Implement
(Planning)          (Breakdown)         (Execution)
```

## Phase Commands

### Phase 1: Create PRD

```
I want to build [feature description].
Please follow the guidance in .ai-dev/create-prd.md to help me create a PRD.
```

**Claude Code shortcut (optional):** `/prd`

**What to expect:**
- AI asks ~5-10 clarifying questions
- You provide specific answers
- AI generates PRD and saves to `.ai-dev/prd/NNNN-feature-name.md`

**Pro tip:** Be detailed in your answers. More context = better PRD.

---

### Phase 2: Generate Tasks

```
Please read .ai-dev/prd/NNNN-[feature-name].md and follow the process
in .ai-dev/generate-tasks.md to create a task list.
```

**Claude Code shortcut (optional):** `/gentasks`

**What to expect:**
- AI reviews PRD and your codebase
- AI shows ~5 high-level parent tasks
- You review and say "Go"
- AI breaks down into sub-tasks
- AI saves to `.ai-dev/tasks/NNNN-[feature-name].md`

**Pro tip:** Review parent tasks carefully before saying "Go". It's easier to adjust the high-level plan than fix sub-tasks later.

---

### Phase 3: Implement

```
Please read .ai-dev/tasks/NNNN-[feature-name].md and follow the
process in .ai-dev/process-task-list.md to implement the feature.
```

**Claude Code shortcut (optional):** `/processtasks`

**What to expect:**
- AI implements one sub-task at a time
- After each sub-task, AI asks "Ready to continue?"
- You respond: "yes", "y", or specific feedback
- After each parent task: tests run, changes committed
- Task list updates with checkmarks ✓

**Pro tip:** Review each sub-task before saying "yes". It's your checkpoint for quality control.

---

## File Naming

| Type | Location | Format | Example |
|------|----------|--------|---------|
| PRD | `.ai-dev/prd/` | `NNNN-feature-name.md` | `0001-user-auth.md` |
| Tasks | `.ai-dev/tasks/` | `NNNN-feature-name.md` | `0001-user-auth.md` |

**Sequence numbers** are 4-digit, zero-padded: 0001, 0002, 0003, etc.

---

## Common Issues & Solutions

### Issue: AI isn't asking clarifying questions (Phase 1)
**Solution:** Make sure you reference the file explicitly:
```
Follow the guidance in .ai-dev/create-prd.md
```

### Issue: AI skips the "Go" confirmation (Phase 2)
**Solution:** Restart and emphasize:
```
Follow the process in .ai-dev/generate-tasks.md - wait for my "Go" before creating sub-tasks
```

### Issue: AI does multiple sub-tasks at once (Phase 3)
**Solution:** Stop and remind:
```
Please follow .ai-dev/process-task-list.md - ONE sub-task at a time, then wait for my approval
```

### Issue: Tests are failing after a sub-task
**Solution:** Don't approve the sub-task. Tell AI:
```
The tests are failing. Please fix the errors before we continue.
```

### Issue: I want to change direction mid-implementation
**Solution:**
```
Pause. I want to modify the approach for the remaining tasks. Let's update the task list first.
```

### Issue: Sub-task is too large
**Solution:**
```
This sub-task is too complex. Please break it into smaller sub-tasks (each ~30 min max).
```

---

## Tips by AI Tool

### Claude Code
- Works great with file references
- Good at following structured prompts
- Say "yes" or "y" to continue between sub-tasks
- Can handle multiple files at once

### Cursor
- May need reminders to check the workflow files
- Works well with explicit commands
- Use Cmd+K to reference workflow files
- Good at maintaining context across tasks

### GitHub Copilot Chat
- Reference files with `@.ai-dev/create-prd.md` syntax
- May need more explicit reminders to pause
- Works better with shorter prompts
- Good for smaller features

### ChatGPT (with file access)
- Upload workflow files to the conversation
- May need to re-upload task list for updates
- Works best with copy-paste of commands
- Good for planning, less good for direct implementation

### Aider / Continue
- Great for command-line workflows
- Excellent at file operations
- May need explicit "/read" commands for workflow files
- Very reliable for the implementation phase

---

## Pro Tips

### Before Starting
1. ✓ Make sure your project is in a clean git state
2. ✓ Have a rough idea of your feature (doesn't need to be detailed)
3. ✓ Know which files/areas of codebase are likely involved

### During PRD Creation
1. ✓ Provide concrete examples in your answers
2. ✓ Think about edge cases and mention them
3. ✓ Review the generated PRD before moving to tasks
4. ✓ It's OK to regenerate the PRD if it's not right

### During Task Generation
1. ✓ Review parent tasks for logical order
2. ✓ Check if any tasks are missing
3. ✓ Look for tasks that might be too large
4. ✓ Once you say "Go", the sub-tasks will follow parent task structure

### During Implementation
1. ✓ Read what the AI did before saying "yes"
2. ✓ Run the code locally if you can
3. ✓ Check the git diff before parent task commits
4. ✓ Pause if something doesn't feel right
5. ✓ It's OK to modify tasks mid-implementation

### After Completion
1. ✓ Review the final implementation
2. ✓ Run the full test suite manually
3. ✓ Check the commit history makes sense
4. ✓ Update documentation if needed

---

## Quick Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| AI generates PRD without questions | Didn't reference create-prd.md | Re-run with explicit file reference |
| No parent tasks shown | Didn't reference generate-tasks.md | Re-run with explicit file reference |
| AI creates all sub-tasks at once | Didn't wait for "Go" | Remind AI to follow the two-phase process |
| AI implements multiple sub-tasks | Didn't reference process-task-list.md | Restart Phase 3 with explicit reference |
| Tests fail during implementation | Code error in sub-task | Don't approve, ask AI to fix |
| Git conflicts during commit | Working directory not clean | Stash or commit other changes first |
| Task list not updating | AI forgot to update file | Remind AI to mark sub-task complete |

---

## When NOT to Use This System

Skip the full 3-phase workflow for:
- ❌ One-line bug fixes
- ❌ Typo corrections
- ❌ Simple refactoring of a single function
- ❌ Quick documentation updates
- ❌ Exploring/reading code

Just ask the AI directly for these simple tasks.

---

## Keyboard Shortcuts (for you)

Common responses during Phase 3:
- `yes` or `y` - Approve and continue to next sub-task
- `no` - Don't approve, AI will ask what to fix
- `pause` - Stop to review or change direction
- `skip` - Move past this sub-task (if not critical)

---

## File Tree Reference

```
your-project/
├── .ai-dev/
│   ├── create-prd.md           # Phase 1 workflow
│   ├── generate-tasks.md       # Phase 2 workflow
│   ├── process-task-list.md    # Phase 3 workflow
│   ├── QUICK-REFERENCE.md      # ← You are here
│   ├── prd/
│   │   ├── .gitkeep
│   │   ├── 0001-feature-a.md
│   │   └── 0002-feature-b.md
│   └── tasks/
│       ├── .gitkeep
│       ├── 0001-feature-a.md
│       └── 0002-feature-b.md
├── src/
└── ...
```

---

## Next Steps

**New to the system?** Start with Phase 1:
```
I want to build [your feature idea].
Please follow the guidance in .ai-dev/create-prd.md to help me create a PRD.
```

**Have questions?** Check the main [README.md](../README.md) for detailed explanations.

**Want to customize?** Edit the workflow files to match your team's process.

---

**Remember:** This system is a guide, not a prison. Adapt it to your needs!
