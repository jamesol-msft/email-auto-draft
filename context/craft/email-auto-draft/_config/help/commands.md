---
format_version: "4.0"
---

# Waves Commands Reference

## Orchestration

For wave orchestration (create, execute, review, complete), use `/craft:go`:

```bash
/craft:go                       # Create, execute, or complete active wave
/craft:go --new                 # Force create new wave
/craft:go ^14                   # Go on wave 14
/craft:go ~03                   # Run just pulse 3
/craft:go --until design        # Stop after design stage
/craft:go --no-review           # Skip stage reviews
/craft:go --dry-run             # Preview what would happen
```

---

## Core Workflow

### /waves:setup
Initialize waves in a project.

```bash
/waves:setup                    # Interactive setup wizard
/waves:setup --name myproject   # Named project
/waves:setup --non-interactive  # CI/CD mode
```

### /waves:status
Quick overview of current project, active wave, and progress.

```bash
/waves:status                   # Single-line overview
/waves:status --json            # JSON output
```

### /waves:show
Detailed view of wave or pulse with full information.

```bash
/waves:show                     # Active wave
/waves:show ^14                 # Specific wave
/waves:show ~03                 # Specific pulse
/waves:show --pulses            # Focus on pulse list
/waves:show --tasks             # Focus on task status
```

---

## Wave Lifecycle

### /waves:edit
Edit wave or pulse properties.

```bash
/waves:edit ^14                 # Interactive property editor
/waves:edit ~03                 # Edit pulse properties
```

### /waves:cancel
Cancel a wave with backup.

```bash
/waves:cancel ^14               # Cancel with backup to _cancelled/
/waves:cancel ^14 --reason "Requirements changed"
/waves:cancel ^14 --dry-run     # Preview without acting
```

### /waves:archive
Archive completed waves to `_archive/`.

```bash
/waves:archive ^14              # Archive completed wave
/waves:archive --all-completed  # Archive all completed waves
/waves:archive --older-than 30  # Archive waves older than 30 days
/waves:archive --dry-run        # Preview
```

### /waves:import
Import commits or topics into an existing wave as pulses.

```bash
/waves:import ^14               # Import into wave 14
/waves:import ^14 --source commits  # From git history
/waves:import ^14 --source topics   # Enter manually
/waves:import ^14 --dry-run         # Preview
```

### /waves:validate
Validate wave metadata and structure with auto-fix.

```bash
/waves:validate                 # Validate all waves
/waves:validate ^14             # Validate wave 14
/waves:validate --fix           # Apply fixes (with confirmation)
/waves:validate --fix --force   # Apply fixes without confirmation
/waves:validate --strict        # Treat warnings as errors
/waves:validate --json          # JSON output
```

---

## Project Management

### /waves:project
Switch projects or manage project-level settings.

```bash
/waves:project                  # Interactive selection
/waves:project backend          # Switch to backend project
/waves:project --list           # List all projects
/waves:project --clear          # Clear active wave
```

### /waves:sync
Sync wave data to/from git repository with conflict detection.

```bash
/waves:sync --push              # Push wave changes
/waves:sync --pull              # Pull remote changes
/waves:sync --both              # Bidirectional sync
/waves:sync --dry-run           # Preview
/waves:sync --force             # Force overwrite
```

---

## Roles & Disciplines

### /waves:act-as
Apply role or discipline guidelines.

```bash
/waves:act-as backend           # Apply single discipline
/waves:act-as portal-shell-dev  # Apply composite role
/waves:act-as backend --discipline  # Force discipline lookup only
/waves:act-as tech-lead --role      # Force role lookup only
/waves:act-as backend --mode foreground  # Apply in foreground mode
```

### /waves:discipline
List, add, edit, remove, and show project disciplines.

```bash
/waves:discipline               # List all disciplines
/waves:discipline --show backend    # View discipline content
/waves:discipline --add backend-django  # Create new discipline
/waves:discipline --edit backend    # Edit existing discipline
/waves:discipline --remove old-disc # Remove discipline
```

### /waves:role
List, add, edit, remove, and show composite roles.

```bash
/waves:role                     # List all roles
/waves:role --show tech-lead    # View role definition
/waves:role --add tech-lead     # Create new role
/waves:role --edit tech-lead    # Edit role
/waves:role --remove old-role   # Remove role
```

---

## Analytics & Visualization

### /waves:search
Full-text search across all waves with TF-IDF ranking.

```bash
/waves:search "authentication"              # Search all waves
/waves:search "oauth" --project waves       # Filter by project
/waves:search "refactor" --type wave        # Search wave files only
/waves:search "api" --role backend          # Filter by role
/waves:search "fix" --limit 5              # Limit results
```

### /waves:metrics
ASCII dashboard with completion rates, planning accuracy, and trends.

```bash
/waves:metrics                  # Full dashboard
/waves:metrics --last 10        # Last 10 waves
/waves:metrics --compact        # Condensed view
/waves:metrics --export csv     # Export data
```

### /waves:graph
Visualize pulse dependencies as ASCII or Mermaid graphs.

```bash
/waves:graph ^14                # ASCII dependency graph
/waves:graph ^14 --format mermaid  # Mermaid output
/waves:graph ^14 --critical-path   # Highlight critical path
```

### /waves:report
Generate shareable reports for stakeholders.

```bash
/waves:report ^14               # Wave completion report
/waves:report --weekly          # Weekly progress
/waves:report --project waves   # Project summary
/waves:report ^14 --format html # HTML output
```

---

## Development Tools

### /waves:compile
Compile command files — validate, resolve dependencies, inline shared utilities.

```bash
/waves:compile commands/status.md  # Compile single command
/waves:compile --all            # Compile all commands
/waves:compile --check          # Validate only (no output)
/waves:compile --emit-js        # Emit JavaScript
```

### /waves:lint
Lint command .md files for undefined functions, forward references, and issues.

```bash
/waves:lint                     # Lint all commands
/waves:lint commands/status.md   # Lint specific file
/waves:lint --fix               # Auto-fix issues
/waves:lint --format json       # JSON output
```

### /waves:optimize
Optimize wave skills and documentation using wave-schema.md reference.

```bash
/waves:optimize                 # Optimize all skills
/waves:optimize --report        # Generate optimization report
```

### /waves:prompt
Display ready-to-use implementation commands for a wave.

```bash
/waves:prompt ^14               # Generate prompts for wave 14
```

### /waves:test-setup
Verify waves setup is correct — checks config, disciplines, and structure.

```bash
/waves:test-setup               # Check current setup
/waves:test-setup --fix         # Fix issues
/waves:test-setup --verbose     # Detailed output
```

### /waves:hooks
Manage stage hooks — list, add, remove, validate.

```bash
/waves:hooks                    # List all hooks
/waves:hooks --add schema-validation --stage design
/waves:hooks --remove my-checklist --stage execution
/waves:hooks --validate         # Validate all hooks
```

---

## Support

### /waves:help
Interactive help system with topics.

```bash
/waves:help                     # Interactive topic menu
/waves:help concepts            # Core concepts
/waves:help commands            # This page
/waves:help workflows           # Common workflows
/waves:help stages              # Stage details
/waves:help disciplines         # Discipline system
/waves:help analytics           # Analytics suite
/waves:help troubleshooting     # Common errors and fixes
/waves:help --quick             # Quick reference card
```

### /waves:feedback
Submit collected plugin feedback to maintainer.

```bash
/waves:feedback                 # Compile and submit feedback
/waves:feedback --list          # List pending feedback
```

---

## Reference Syntax

### Wave References (^)
```
^14                    # Order number
^command-expansion     # Slug
^04ab85                # UUID (6 chars)
14+command-expansion   # Order+slug
```

### Pulse References (~)
```
~1                     # Order (within active wave)
~setup                 # Slug
~dfadb0                # UUID (6 chars)
```

---

## Common Flags

| Flag | Description |
|------|-------------|
| `--project` | Specify project (default: auto-detect) |
| `--dry-run` | Preview without making changes |
| `--fix` | Apply fixes (for validate) |
| `--force` | Skip confirmation prompts |
| `--json` | JSON output |

---

## See Also

- `/waves:help workflows` - Common workflow patterns
- `/waves:help concepts` - Core concepts explained
- `/waves:help troubleshooting` - Common errors and fixes
