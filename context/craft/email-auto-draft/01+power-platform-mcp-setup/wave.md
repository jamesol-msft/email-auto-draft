# Wave 1: Power Platform MCP Setup

**UUID**: 70776d | **Status**: In Progress

## Objective

Build Power Platform Connector MCP Server and email-draft skill to enable auto-drafting email replies via Claude Code.

## Plan

This wave implements Phases 1-6 from email-autodraft-plan.md:
1. Setup plugin directory structure (craftworks-based)
2. Build Power Platform Connector MCP Server (C# executable)
3. Configure MCP Server (.mcp.json)
4. Create email-draft skill (3-stage workflow)
5. Create plugin manifest
6. Write documentation

## Success Criteria

- MCP server builds and exposes 5 tools via MCP protocol
- Plugin installs successfully in Claude Code
- /email-draft skill completes end-to-end workflow in <3 minutes
- Documentation covers setup, configuration, and usage

## Pulses

See `pulses/01+planning.md` for detailed planning document.

Implementation pulses:
- ~2: build-mcp-server (execution)
- ~3: configure-mcp (execution)
- ~4: create-email-skill (execution)
- ~5: test-integration (validation)
- ~6: write-documentation (documentation)
