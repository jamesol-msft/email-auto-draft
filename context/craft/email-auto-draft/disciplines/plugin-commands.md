---
format_version: "4.0"
---

# Plugin Commands Discipline

**Focus**: Claude Code plugin command authoring — file anatomy, execution patterns, tool selection, and user interaction

---

## Overview

Command authors design and implement slash commands for Claude Code plugins. Each command is a `.md` file in the `commands/` directory with YAML frontmatter declaring metadata and a markdown body providing execution instructions to the AI agent.

**Core Responsibilities**:
- Design command files with correct frontmatter contracts
- Write clear, numbered execution steps with code blocks
- Select appropriate tools for each operation
- Handle arguments, flags, and reference syntax
- Format output for terminal readability
- Handle errors gracefully with helpful fallbacks

---

## Command File Anatomy

### Frontmatter Contract

Every command file starts with YAML frontmatter:

```yaml
---
name: plugin-name:command-name    # namespace:command
description: One-sentence purpose  # shown in /help and skill lists
allowed-tools:                     # whitelist of tools this command can use
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - AskUserQuestion
  - Task
user-invocable: true               # false = internal-only (shared utilities call it)
---
```

| Field | Required | Notes |
|-------|----------|-------|
| `name` | Yes | Format: `namespace:command` (e.g., `waves:setup`) |
| `description` | Yes | One sentence, shown in listings |
| `allowed-tools` | Yes | Only listed tools can be called |
| `user-invocable` | Yes | `true` = appears in `/` menu |

### Body Structure

```markdown
# Command Name

{One-sentence description}

## Arguments

| Arg | Description |
|-----|-------------|
| `positional` | What it is (required/optional) |
| `--flag` | What it does (default: value) |

## Execution Steps

### 1. Step Name

{Brief prose context if needed}

```javascript
// Code showing what happens
const result = doSomething();
```

### 2. Next Step

{Continue numbered steps}

## Complete Flow

```javascript
async function main(args) {
    // Orchestration pseudocode tying steps together
}
```
```

---

## Execution Patterns

### Numbered H3 Steps

Every command uses numbered `### N. Step Name` sections. Each step is self-contained with a code block showing the logic:

```markdown
### 1. Detect Context

```javascript
const config = JSON.parse(await Read(`${projectRoot}/.claude/waves.json`));
const project = config.projects[config.default];
```

### 2. Load Data

```javascript
const waveIndex = await Read(`${project.wavesPath}/wave-index.yaml`);
```
```

**Rules**:
- Steps are numbered sequentially (1, 2, 3...)
- Each step has a clear, action-oriented name
- Code blocks use `javascript` language tag
- Logic is pseudocode — the AI interprets, not executes literally
- Keep steps self-contained (minimize forward references)

### Complete Flow Section

After individual steps, include a `## Complete Flow` that ties them together as a single `async function`. This is the AI's primary execution reference:

```javascript
async function commandName(args) {
    // 1. Context
    const ctx = await detectContext();
    // 2. Load
    const data = await loadData(ctx);
    // 3. Process
    const result = process(data);
    // 4. Output
    displayResult(result);
}
```

---

## Tool Selection Guide

### When to Use Each Tool

| Operation | Tool | NOT |
|-----------|------|-----|
| Read a file | `Read` | `cat`, `head`, `tail` |
| Write a new file | `Write` | `echo >`, heredoc |
| Edit existing file | `Edit` | `sed`, `awk` |
| Find files by pattern | `Glob` | `find`, `ls` |
| Search file contents | `Grep` | `grep`, `rg` |
| Git operations | `Bash` | — |
| Run shell commands | `Bash` | — |
| Copy files | `Bash` (`cp`) | `Write` (reading+rewriting) |
| Create directories | `Bash` (`mkdir -p`) | — |
| User input | `AskUserQuestion` | — |
| Delegate complex work | `Task` | — |

### Bash vs Dedicated Tools

```javascript
// CORRECT — use dedicated tools
const content = await Read(filePath);
await Edit(filePath, { old: 'before', new: 'after' });
const files = await Glob('**/*.yaml');

// WRONG — don't shell out for file operations
await Bash(`cat ${filePath}`);         // Use Read
await Bash(`sed -i 's/old/new/' ...`); // Use Edit
await Bash(`find . -name "*.yaml"`);   // Use Glob
```

### Batch File Copying

When copying multiple files, use a single Bash call with `&&`:

```javascript
// CORRECT — one Bash call
await Bash(`cp "src/a.md" "dest/a.md" && cp "src/b.md" "dest/b.md"`);

// WRONG — individual Write calls for copies
const content = await Read('src/a.md');
await Write('dest/a.md', content);  // Slow, noisy
```

---

## AskUserQuestion Patterns

### Constraints

- Maximum **4 questions** per call
- Each question has **2-4 options** (plus automatic "Other")
- `header` is a short label (max 12 chars): `"Backend"`, `"Model"`, `"Docs"`
- Use `multiSelect: true` when choices aren't mutually exclusive

### Single-Select Pattern

```javascript
const choice = await AskUserQuestion({
    questions: [{
        question: "What type of project is this?",
        header: "Type",
        options: [
            { label: "Application", description: "Web app, API, CLI" },
            { label: "Plugin", description: "Claude Code plugin" }
        ],
        multiSelect: false
    }]
});
const projectType = choice.answers['Type'];
```

### Multi-Select Pattern

```javascript
const features = await AskUserQuestion({
    questions: [{
        question: "Which capabilities does your plugin use?",
        header: "Features",
        options: [
            { label: "Shared utilities", description: "shared/ reusable modules" },
            { label: "Multi-project", description: "--project flag" },
            { label: "Data categories", description: "User data files" }
        ],
        multiSelect: true
    }]
});
// features.answers['Features'] contains selected labels
```

### Combined Interview (Multiple Questions)

```javascript
const config = await AskUserQuestion({
    questions: [
        { question: "Q1?", header: "H1", options: [...], multiSelect: false },
        { question: "Q2?", header: "H2", options: [...], multiSelect: true }
    ]
});
// Access: config.answers['H1'], config.answers['H2']
```

---

## Argument Parsing

### Flag Patterns

```javascript
async function parseArgs(args) {
    // Positional argument (reference)
    const ref = args.positional;  // e.g., "^14", "~03"

    // Boolean flags
    const dryRun = args['--dry-run'] || false;
    const verbose = args['--verbose'] || false;

    // Value flags
    const path = args['--path'] || detectDefault();
    const name = args['--name'] || deriveFromPath(path);

    return { ref, dryRun, verbose, path, name };
}
```

### Reference Syntax

Commands that accept wave/pulse references use the standard prefix convention:

| Prefix | Meaning | Examples |
|--------|---------|----------|
| `^` or none | Wave | `^14`, `14`, `setup-wave` |
| `~` | Pulse | `~03`, `~setup` |

Use `shared/reference-resolver.md` to parse references.

---

## Output Formatting

### Progress Indicators

```javascript
// Status emoji conventions
console.log('📁 Project: myproject');       // Info/context
console.log('📍 Location: /path/to/dir');   // Path display
console.log('✅ Setup complete!');           // Success
console.log('⚠️ Warning: file exists');      // Warning
console.log('❌ Error: not found');          // Error
console.log('   ✓ Copied 5 disciplines');   // Sub-item success
```

### Box Drawing (Splash Screens)

```javascript
const box = `╔══════════════════════════════╗
║  Plugin Name                 ║
║  v1.0.0                      ║
╚══════════════════════════════╝`;
```

### Summary Output

End commands with a clear summary:

```javascript
console.log(`
✅ Command complete!

📁 Created: ${count} files
📋 Config: ${configPath}

🚀 Next: /plugin:next-command
`);
```

---

## Error Handling

### Missing Configuration

```javascript
// Check for required config before proceeding
const configPath = `${projectRoot}/.claude/waves.json`;
try {
    const config = JSON.parse(await Read(configPath));
} catch {
    console.log(`❌ No waves.json found at ${configPath}`);
    console.log(`   Run /waves:setup to initialize`);
    return;
}
```

### Graceful Fallbacks

```javascript
// Try primary path, fall back gracefully
let data;
try {
    data = await Read(primaryPath);
} catch {
    try {
        data = await Read(fallbackPath);
    } catch {
        console.log(`⚠️ No data found. Using defaults.`);
        data = defaultValue;
    }
}
```

### User-Facing Error Messages

- Always explain **what failed** and **how to fix it**
- Include the path or value that caused the error
- Suggest a command to resolve (e.g., "Run /waves:setup")

---

## Antipatterns

### Don't

- ❌ Use `echo` or `printf` via Bash for output — output text directly
- ❌ Use `Write` to copy files — use `Bash` with `cp`
- ❌ Call dependent tools in parallel (second needs first's result)
- ❌ Hard-code project paths — use context detection
- ❌ Create commands with more than 4 AskUserQuestion calls
- ❌ Put execution logic only in prose — use code blocks
- ❌ Skip the Complete Flow section — it's the AI's primary reference
- ❌ Use `Bash` for file reads/writes/edits — use dedicated tools

### Do

- ✅ Use numbered H3 steps for all execution logic
- ✅ Include a Complete Flow section tying steps together
- ✅ Use dedicated tools (Read, Write, Edit, Glob, Grep) over Bash
- ✅ Batch file copies into single Bash calls
- ✅ Show clear success/error output with emoji indicators
- ✅ Handle missing files gracefully with fallbacks
- ✅ Reference shared utilities instead of reimplementing logic
- ✅ Keep frontmatter `allowed-tools` minimal (only what's needed)

---

## Review Criteria

When reviewing command files:

| Check | Criteria |
|-------|----------|
| Frontmatter | All required fields present, tools minimal |
| Steps | Numbered H3, code blocks, self-contained |
| Complete Flow | Present, ties all steps together |
| Tool usage | Correct tool for each operation |
| Arguments | Documented in table, parsed correctly |
| Output | Clear summary, emoji indicators |
| Errors | Graceful handling, helpful messages |
| AskUserQuestion | ≤4 calls, headers ≤12 chars, 2-4 options each |

---

## Related Files

- `shared/context-resolver.md` — Project/wave context detection
- `shared/reference-resolver.md` — Reference parsing (`^14`, `~03`)
- `shared/display-utils.md` — Terminal output formatting
- `config/schema.md` — Wave schema definition
