# AI Dev Starter Kit

A lightweight, reusable workflow system for planning and implementing features with AI assistants like Claude Code, Cursor, and other AI development tools.

## What is This?

This is a **starter kit** you drop into any project to enable structured, AI-assisted feature development. It uses a simple 3-phase workflow that breaks down complex features into manageable, reviewable steps.

Think of it as a "project scaffolding system" for AI-powered development - helping you go from idea to implementation in a controlled, step-by-step manner.

## Quick Start

### Installation

Copy this `.ai-dev/` directory into the root of your project:

```bash
# Option 1: Clone and copy
git clone https://github.com/yourusername/ai-dev-starter-kit.git
cp -r ai-dev-starter-kit/.ai-dev /path/to/your/project/

# Option 2: Download and extract
# Download the .ai-dev folder and place it in your project root
```

Your project structure will look like:
```
your-project/
├── .ai-dev/
│   ├── create-prd.md
│   ├── generate-tasks.md
│   ├── process-task-list.md
│   ├── prd/              # PRDs will be saved here
│   └── tasks/            # Task lists will be saved here
├── .claude/              # Optional: Copy commands/ for slash commands
│   └── commands/
│       ├── prd.md
│       ├── gentasks.md
│       └── processtasks.md
├── src/
├── package.json
└── ...
```

**Optional for Claude Code users:** Also copy the `.claude/commands/` directory to enable convenient slash commands (`/prd`, `/gentasks`, `/processtasks`).

### Usage

The system has three phases, each with a simple command pattern:

**Phase 1: Create a PRD**
```
I want to build [feature description].
Please follow the guidance in .ai-dev/create-prd.md to help me create a PRD.
```

**Phase 2: Generate Tasks**
```
Please read .ai-dev/prd/0001-[feature-name].md and follow the process
in .ai-dev/generate-tasks.md to create a task list.
```

**Phase 3: Implement**
```
Please read .ai-dev/tasks/0001-[feature-name].md and follow the
process in .ai-dev/process-task-list.md to implement the feature.
```

<details>
<summary>Claude Code users: Shortcut slash commands available</summary>

If you copied the `.claude/commands/` directory, you can use these shortcuts:

```
/prd           # Phase 1: Create a PRD
/gentasks      # Phase 2: Generate tasks from a PRD
/processtasks  # Phase 3: Implement tasks
```

These are optional convenience commands that work only in Claude Code.
</details>

## The 3-Phase Workflow

### Phase 1: Create PRD (`create-prd.md`)

Creates a Product Requirements Document that defines the feature scope, purpose, and requirements.

**What happens:**
- AI asks clarifying questions about your feature
- You answer with specific details
- AI generates a structured PRD document
- Saves to `.ai-dev/prd/0001-[feature-name].md`

**Output:** A comprehensive PRD with goals, user stories, functional requirements, and success metrics.

---

### Phase 2: Generate Tasks (`generate-tasks.md`)

Transforms a PRD into granular, actionable implementation tasks with clear sequencing.

**What happens:**
- AI analyzes your PRD
- Reviews your codebase for existing patterns
- Creates high-level parent tasks and asks for approval
- After you say "Go", breaks down into detailed sub-tasks
- Saves to `.ai-dev/tasks/0001-[feature-name].md`

**Output:** A hierarchical task list with parent tasks and numbered sub-tasks.

---

### Phase 3: Process Tasks (`process-task-list.md`)

Guides the AI to work through tasks sequentially with human checkpoints.

**What happens:**
- AI works on one sub-task at a time
- Stops and asks for approval after each sub-task
- Runs tests after completing parent tasks
- Commits changes with proper commit messages
- Updates the task list with checkmarks as progress is made

**Output:** Fully implemented feature with tested, committed code.

## Complete Example Workflow

```bash
# 1. Create PRD
You: "I want to add a user profile editing feature. Follow .ai-dev/create-prd.md"
AI: [Asks clarifying questions, creates PRD in .ai-dev/prd/]

# 2. Generate tasks
You: "Read .ai-dev/prd/0001-user-profile.md and follow .ai-dev/generate-tasks.md"
AI: [Creates high-level tasks]
You: "Go"
AI: [Breaks down into sub-tasks, saves to .ai-dev/tasks/0001-user-profile.md]

# 3. Implement
You: "Read .ai-dev/tasks/0001-user-profile.md and follow .ai-dev/process-task-list.md"
AI: [Completes sub-task 1.1]
You: "yes"
AI: [Completes sub-task 1.2]
You: "yes"
... continues until all tasks done
```

## File Organization

```
.ai-dev/
├── create-prd.md          # Phase 1: PRD creation workflow
├── generate-tasks.md      # Phase 2: Task generation workflow
├── process-task-list.md   # Phase 3: Implementation workflow
├── prd/                   # Generated PRDs
│   ├── 0001-user-profile.md
│   ├── 0002-api-integration.md
│   └── ...
└── tasks/                 # Generated task lists
    ├── 0001-user-profile.md
    ├── 0002-api-integration.md
    └── ...
```

**Naming Convention:**
- PRDs: `.ai-dev/prd/NNNN-feature-name.md`
- Tasks: `.ai-dev/tasks/NNNN-feature-name.md`
- Sequence numbers (NNNN) are zero-padded 4-digit numbers: 0001, 0002, etc.

## Why Use This System?

**For Complex Features:**
- ✅ New features with multiple components
- ✅ Complex refactoring across multiple files
- ✅ Major architectural changes
- ✅ Features requiring careful planning and testing

**Benefits:**
- **Structured Development** - Clear progression from idea to implementation
- **Quality Control** - Review and approve each step before proceeding
- **Complexity Management** - Large features broken into small, manageable pieces
- **Better AI Reliability** - Sequential tasks are more reliable than large monolithic requests
- **Progress Tracking** - Visual checkmarks show what's done vs. pending
- **Portable** - Drop into any project, works with any AI assistant

**Not Recommended For:**
- ❌ Simple one-line edits or bug fixes
- ❌ Quick refactoring of a single function
- ❌ Reading/exploring code without changes
- ❌ Answering questions about existing code

## Tips for Success

1. **Be Specific** - Provide detailed context when creating PRDs
2. **Review PRDs** - Make sure the PRD captures your requirements before generating tasks
3. **Review High-Level Tasks** - Approve the parent tasks before AI generates sub-tasks
4. **One at a Time** - Stick to the one-sub-task-at-a-time workflow during implementation
5. **Test Frequently** - Tests run automatically after each parent task completion
6. **Use for Complex Work** - This system shines for multi-step features, not simple edits

## Quick Reference Commands

### Creating a PRD
```
Follow .ai-dev/create-prd.md to help me create a PRD for [feature description]
```

### Generating Tasks
```
Read .ai-dev/prd/NNNN-[feature].md and follow .ai-dev/generate-tasks.md
```

### Implementing
```
Read .ai-dev/tasks/NNNN-[feature].md and follow .ai-dev/process-task-list.md
```

**Claude Code users:** If you installed the slash commands, you can use `/prd`, `/gentasks`, and `/processtasks` as shortcuts.

## Customization

The three workflow files ([create-prd.md](create-prd.md), [generate-tasks.md](generate-tasks.md), [process-task-list.md](process-task-list.md)) are templates you can customize for your project:

- Modify PRD structure to match your documentation standards
- Adjust task generation to fit your development workflow
- Customize commit message formats
- Add project-specific testing requirements
- Include your code style guidelines

## Git Configuration

Add to your `.gitignore` (optional):
```
# Keep workflow files but optionally ignore generated artifacts
# .ai-dev/prd/
# .ai-dev/tasks/
```

Or commit everything to track your feature planning history.

## Compatible AI Tools

This system works with any AI assistant that can:
- Read markdown files
- Follow structured prompts
- Create/edit files in your project

**Tested with:**
- Claude Code
- Cursor
- GitHub Copilot Chat
- ChatGPT (with file access)
- Aider
- Continue

## Contributing

This is a starter kit meant to be customized per project. Feel free to:
- Fork and adapt for your workflow
- Share improvements back to the community
- Create variations for specific frameworks or languages

---

**Source:** Based on [ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks) by snarktank
