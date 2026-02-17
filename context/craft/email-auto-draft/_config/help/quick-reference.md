---
format_version: "4.0"
---

# Waves Quick Reference

## Reference Syntax
```
^14              Wave by order number
^command-expansion  Wave by slug
^04ab85          Wave by UUID (6 chars)

~1               Pulse by order (within active wave)
~setup           Pulse by slug
~dfadb0          Pulse by UUID
```

## Orchestration
```
/craft:go                       Create, execute, or complete active wave
/craft:go --new                 Force create new wave
/craft:go ^14                   Go on wave 14
/craft:go ~03                   Run just pulse 3
/craft:go --until design        Stop after design stage
/craft:go --no-review           Skip stage reviews
/craft:go --dry-run             Preview what would happen
```

## Core Commands
```
/waves:setup                    Initialize waves in project
/waves:status                   Quick overview (project | wave | stage)
/waves:show ^14                 Detailed wave view
/waves:show ~03                 Detailed pulse view
/waves:edit ^14                 Modify wave properties
/waves:project                  Switch projects
/waves:project --list           List all projects
/waves:help                     Interactive help system
```

## Wave Lifecycle
```
Planning → Design → Execution → Validation → Documentation
    ↓         ↓         ↓           ↓            ↓
 Review    Review    Review     Review       Review
(blocking) (blocking) (non-block) (blocking)  (blocking)
```

## Lifecycle Commands
```
/waves:cancel ^14               Cancel wave (backup to _cancelled/)
/waves:archive ^14              Archive completed wave to _archive/
/waves:import ^14               Import commits as pulses
/waves:validate                 Validate all waves
/waves:validate ^14 --fix       Fix issues in wave 14
/waves:sync --push              Push wave changes to git
/waves:sync --pull              Pull remote changes
```

## Roles & Disciplines
```
/waves:act-as backend           Apply single discipline
/waves:act-as portal-shell-dev  Apply composite role
/waves:act-as backend --discipline  Force discipline lookup
/waves:act-as tech-lead --role      Force role lookup
/waves:discipline               List all disciplines
/waves:discipline --show backend    View discipline content
/waves:discipline --add new-disc    Create new discipline
/waves:role                     List all composite roles
/waves:role --show tech-lead    View role definition
/waves:role --add tech-lead     Create new role
```

## Analytics & Visualization
```
/waves:search "query"           Full-text search (TF-IDF ranked)
/waves:search "api" --role backend  Filter by role
/waves:metrics                  Performance dashboard
/waves:metrics --last 10        Last 10 waves
/waves:graph ^14                Pulse dependency graph (ASCII)
/waves:graph ^14 --format mermaid  Mermaid output
/waves:report ^14               Wave completion report
/waves:report --weekly          Weekly progress
```

## Development Tools
```
/waves:compile --all            Compile all command files
/waves:lint                     Lint command .md files
/waves:lint --fix               Auto-fix lint issues
/waves:optimize                 Optimize wave skills
/waves:prompt ^14               Generate implementation prompts
/waves:test-setup               Verify setup is correct
/waves:hooks                    List stage hooks
/waves:hooks --add hook --stage design  Add hook
```

## Support
```
/waves:help                     Interactive help menu
/waves:help concepts            Core concepts
/waves:help commands            Full command reference
/waves:help workflows           Common workflows
/waves:help troubleshooting     Common errors and fixes
/waves:feedback                 Submit plugin feedback
```

## Directory Structure
```
context/waves/
├── _config/
│   ├── wave-index.yaml    # Wave registry + active wave
│   ├── settings.yaml      # Project settings
│   ├── sync-state.yaml    # Git sync tracking
│   ├── disciplines/       # Discipline definitions
│   └── roles/             # Composite role definitions
├── _archive/              # Archived completed waves
│   ├── index.yaml         # Archive registry
│   └── 2026-Q1/           # Quarterly organization
├── _cancelled/            # Cancelled wave backups
│   └── {timestamp}-{slug}/
└── 14+command-expansion/  # Wave directory
    ├── wave.md            # Wave overview
    ├── _meta.yaml         # Wave metadata
    ├── pulses/            # Pulse files
    ├── roles/             # Role tracking
    ├── planning/          # Planning artifacts
    ├── design/            # Design artifacts
    ├── execution/         # Execution notes
    ├── validation/        # Validation artifacts
    └── documentation/     # Documentation deliverables
```

## Settings Locations
```
~/.claude/waves-settings.yaml   # Installation (user defaults)
_config/settings.yaml           # Project (overrides)
```

## Common Workflows

**Start new feature:**
```
/craft:go --new
```

**Resume work:**
```
/waves:status → /craft:go
```

**Cancel and restart:**
```
/waves:cancel ^N --reason "Changed direction" → /craft:go --new
```

**Archive completed wave:**
```
/waves:archive ^N
```

**Sync with git:**
```
/waves:sync --push
/waves:sync --pull
/waves:sync --both
```

**Apply composite role:**
```
/waves:act-as portal-shell-developer
```

## See Also

- `/waves:help commands` - Full command reference with all arguments
- `/waves:help workflows` - Detailed workflow patterns
- `/waves:help concepts` - Core concepts explained
