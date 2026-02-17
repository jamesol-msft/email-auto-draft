# Pulse 5: Update Plugin Manifest

**Stage**: execution | **Role**: backend | **Status**: pending

## Objective

Update .claude-plugin/plugin.json to v2.0.0, add cross-platform support, and remove mcpServers reference (no longer needed).

## Tasks

- [ ] Update version to "2.0.0"
- [ ] Update description to reflect HTTP proxy approach
- [ ] Add platform array: ["win32", "darwin", "linux"]
- [ ] Remove mcpServers field (if present)
- [ ] Verify plugin.json is valid JSON
- [ ] Test plugin installation
- [ ] Verify skill appears in Claude Code

---

## Plugin Manifest Updates

### Version Change
```json
{
  "version": "2.0.0"
}
```

### Description Update
```json
{
  "description": "Auto-draft email replies using Microsoft Agent 365 Mail via HTTP proxy"
}
```

### Platform Support
```json
{
  "platform": ["win32", "darwin", "linux"]
}
```

### Remove mcpServers
```json
// Remove this field:
{
  "mcpServers": "./.mcp.json"
}
```

---

## Complete manifest.json (v2.0.0)

```json
{
  "name": "email-auto-draft",
  "version": "2.0.0",
  "description": "Auto-draft email replies using Microsoft Agent 365 Mail via HTTP proxy",
  "author": {
    "name": "James Oleinik",
    "email": "james.oleinik@microsoft.com"
  },
  "license": "MIT",
  "skills": "./skills/",
  "platform": ["win32", "darwin", "linux"]
}
```

---

## Success Criteria

- [ ] plugin.json version is 2.0.0
- [ ] Description mentions HTTP proxy
- [ ] Platform array includes all 3 OSes
- [ ] mcpServers field removed
- [ ] Valid JSON (no syntax errors)
- [ ] Plugin installs successfully

---

## Notes

**Key Changes from v1.0**:
- Version: 1.0.0 → 2.0.0
- Description: Updated to mention HTTP proxy
- Added: platform field for cross-platform support
- Removed: mcpServers reference (no MCP server needed)
