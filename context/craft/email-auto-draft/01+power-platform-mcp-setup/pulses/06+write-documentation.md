# Pulse 6: write-documentation

**Stage**: documentation | **Role**: technical-writer | **Status**: pending

## Objective

Write README with setup guide, configuration, usage examples, troubleshooting

## Tasks

### README.md
- [ ] Overview section:
  - [ ] Plugin description: Auto-draft email replies using Power Platform Outlook connector
  - [ ] **CRITICAL**: Emphasize plugin SAVES DRAFTS ONLY, does NOT send emails
  - [ ] Key features: 3-stage workflow, MSAL/WAM auth, MCP integration
- [ ] Prerequisites section:
  - [ ] Windows 10/11 (for PowerPlatformConnectorSkill.exe)
  - [ ] .NET 8.0 Runtime
  - [ ] Microsoft 365 account with Outlook access
  - [ ] Azure AD tenant ID
  - [ ] Power Platform environment ID
  - [ ] Link to Microsoft documentation for admin setup
- [ ] Installation section:
  - [ ] Build MCP server: `cd workiqdatateam/poc/PowerPlatformConnectorSkill && dotnet build -c Release`
  - [ ] Copy to plugin: `mkdir -p mcp-server && cp bin/Release/net8.0/*.exe *.dll mcp-server/`
  - [ ] Install plugin: `claude plugin install .`
- [ ] Configuration section:
  - [ ] Edit .mcp.json with tenant and environment IDs
  - [ ] How to find tenant ID (link to Azure portal)
  - [ ] How to find environment ID (link to Power Platform admin)
  - [ ] First run: interactive authentication (MSAL/WAM)
  - [ ] Token cache location: %LOCALAPPDATA%\PowerPlatformConnectorSkill\authCache
- [ ] Usage section:
  - [ ] Run `/email-draft` command
  - [ ] Step 1: Authenticate with Outlook (OAuth browser flow)
  - [ ] Step 2: Select email from unread list
  - [ ] Step 3: Review and save AI-generated draft
  - [ ] **Important**: Manually review and send draft from Outlook client
- [ ] Architecture diagram section:
  - [ ] Claude Code → Plugin → MCP Server → Power Platform → Outlook
  - [ ] 5 MCP tools, 3 Outlook operations
- [ ] Troubleshooting section:
  - [ ] Authentication errors → Re-authenticate via interactive prompt
  - [ ] Connection not found → Create connection first
  - [ ] Operation not found → Verify connector operations list
  - [ ] .NET SDK not found → Install .NET 8.0 SDK
  - [ ] Permission denied → Check Azure AD and Power Platform access

### CHANGELOG.md
- [ ] Version 1.0.0 (2026-02-16)
  - [ ] Initial release
  - [ ] MCP server integration
  - [ ] 3-stage email workflow
  - [ ] Draft-only functionality (no automatic sending)

### API Documentation (docs/api.md)
- [ ] MCP Server Tools:
  - [ ] Document 5 tool signatures
  - [ ] Parameter schemas
  - [ ] Response formats
- [ ] Office 365 Connector Operations:
  - [ ] GetEmailsV3: List emails with filtering
  - [ ] GetEmailV2: Get specific email by ID
  - [ ] DraftEmail: Create email draft
  - [ ] Parameter examples and response schemas

## Success Criteria

- README.md complete with all sections
- Installation steps tested and verified
- Configuration guidance clear and accurate
- Usage examples demonstrate end-to-end workflow
- Troubleshooting covers common issues
- CHANGELOG.md tracks version history
- API documentation provides developer reference
- Draft-only behavior prominently documented
