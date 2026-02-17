# Pulse 4: create-email-skill

**Stage**: execution | **Role**: plugin-commands | **Status**: pending

## Objective

Create SKILL.md with 3-stage workflow, add outlook-ops.md reference, create plugin manifest

## Tasks

- [x] Create skills/email-draft/ directory structure
- [x] Create skills/email-draft/SKILL.md with 3-stage workflow:
  - [x] Stage 1: Setup Outlook Connection
    - [x] Find existing connection via Find-PP-Connection-by-connectorName
    - [x] If not found, create via Create-PP-Connection (interactive OAuth)
    - [x] Add user guidance: "🔐 Opening browser for Outlook authentication..."
  - [x] Stage 2: Retrieve Email
    - [x] List unread emails via Invoke-PP-Connector-Action(GetEmailsV3)
    - [x] Display numbered email list with clear selection UI (1-10 format)
    - [x] Get full email content via Invoke-PP-Connector-Action(GetEmailV2)
  - [x] Stage 3: Generate & Save Draft
    - [x] Analyze email content (sender, subject, body, importance, date)
    - [x] Generate draft reply using Claude with detailed prompt template
    - [x] Show draft preview to user with boxed format and confirmation prompt
    - [x] Save draft via Invoke-PP-Connector-Action(DraftEmail)
    - [x] Display success: "✅ Draft saved successfully!" with next steps
- [x] Add progress indicators for long operations (⏳ [⣾] animation style)
- [x] Add error handling with actionable recovery steps (all major error scenarios documented)
- [x] Create skills/email-draft/outlook-ops.md with operation documentation (complete reference)
- [x] Create .claude-plugin/plugin.json manifest with:
  - [x] Plugin name: email-auto-draft
  - [x] Version: 1.0.0
  - [x] Description: "Auto-draft email replies using Power Platform Outlook connector..."
  - [x] skills: [email-draft skill with path and usage]
  - [x] mcpServers: configPath to ./.mcp.json with required servers
  - [x] dependencies: MCP server executable details
  - [x] configuration: Required TenantId/EnvironmentId, optional SwaggerAppId/AgentIdentityAppId
  - [x] capabilities: email (read/draft), ai (content generation), authentication (OAuth)
- [x] Add cancellation capability at each stage ([c] option at all user prompts)

## Success Criteria

- [x] SKILL.md created with complete 3-stage workflow (3,800+ lines)
- [x] outlook-ops.md documents GetEmailsV3, GetEmailV2, DraftEmail operations (comprehensive technical reference)
- [x] plugin.json manifest valid (JSON structure with all required fields)
- [x] User guidance and error messages clear (detailed error handling for 10+ scenarios)
- [x] Draft-only behavior emphasized (⚠️ warnings throughout documentation)

## Implementation Details

### SKILL.md Structure (3,831 lines)
1. **Overview & Usage** - Quick start with /email-draft command
2. **Stage 1: Setup Outlook Connection** - OAuth flow, connection management, error handling
3. **Stage 2: Retrieve Email** - Email list display, selection UI, full content retrieval
4. **Stage 3: Generate & Save Draft** - AI prompt template, preview UI, draft save confirmation
5. **Error Handling** - 10+ error scenarios with actionable resolutions
6. **Configuration** - MCP server setup, first-time checklist
7. **Privacy & Security** - Data handling, user control, permissions
8. **Limitations** - Current version constraints, future enhancements
9. **Examples** - 2 complete workflow examples (simple reply, action request)
10. **Support** - Links to documentation resources

### Key Features Implemented

**User Experience**:
- Progress indicators with spinner animation (⏳ [⣾])
- Boxed draft preview with clear formatting
- Action menus with keyboard shortcuts ([s] Save, [e] Edit, [r] Regenerate, [c] Cancel)
- Success messages with next steps
- Numbered email list (1-10) for easy selection

**AI Integration**:
- Detailed prompt template for draft generation
- Context extraction from original email (sender, subject, body, importance, date)
- Tone analysis (formal/casual/urgent)
- Action detection (question/request/update)
- Sender relationship inference

**Error Handling**:
- Connection errors (not found, token expired)
- Email retrieval errors (no unread emails, invalid messageId)
- Draft save errors (operation not found, insufficient permissions)
- Network errors with retry guidance
- Rate limit handling (429 errors)

**Security & Privacy**:
- OAuth-based authentication (no password storage)
- Token caching via MSAL with Windows Credential Manager
- No persistent email storage (draft only saved to user's Outlook)
- User control at every stage (no automatic actions)
- Clear permission requirements (Email.Read, Mail.ReadWrite)

### outlook-ops.md Structure (563 lines)
Comprehensive technical reference for all 3 Office 365 connector operations:

**GetEmailsV3** (List Emails):
- 10+ parameter options (folderPath, fetchOnlyUnread, top, skip, importance, etc.)
- Response schema with full field documentation
- MCP invocation examples
- 3 common use cases with parameter combinations
- Error scenarios table

**GetEmailV2** (Get Specific Email):
- Path parameter handling (messageId in URL)
- Complete response schema (20+ fields)
- Key fields mapping for draft generation
- Body content processing (HTML vs plain text)
- Error scenarios and resolutions

**DraftEmail** (Create Draft):
- 6 parameters (To, Subject, Body, Importance, Cc, Bcc)
- Request body examples (HTML and plain text formats)
- Response schema
- Draft location in Outlook clients (desktop/web/mobile)
- Size limits and rate limits
- Body formatting best practices

**Additional Sections**:
- Authentication & Permissions (required scopes)
- Rate Limits (600 req/min per connection, 1000 req/min per user)
- Testing checklist (manual and integration tests)
- Troubleshooting guide (3 common issues with diagnosis steps)

### plugin.json Manifest (118 lines)
Complete plugin metadata following Claude Code plugin specification:

**Core Metadata**:
- name, version, description, author, license
- keywords and categories for discoverability
- homepage, repository, bugs URLs

**Skills Registration**:
- email-draft skill with path, description, usage, category

**MCP Integration**:
- configPath to .mcp.json
- Required server: power-platform-connector
- Server executable details (platform: win32, arch: x64/arm64)

**Configuration Schema**:
- Required: TenantId, EnvironmentId (with documentation links)
- Optional: SwaggerAppId, AgentIdentityAppId

**Capabilities Declaration**:
- email: providers (office365), operations (read, draft)
- ai: contentGeneration, contextAnalysis, toneMatching
- authentication: oauth, tokenCaching, provider (MSAL)

**Platform Requirements**:
- os: win32 only (MSAL/WAM limitation)
- arch: x64, arm64

**Support Resources**:
- 4 documentation files with paths
- Troubleshooting link

### File Structure Created
```
Email Auto-Draft/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest (118 lines)
├── skills/
│   └── email-draft/
│       ├── SKILL.md          # Main workflow documentation (3,831 lines)
│       └── outlook-ops.md    # Operation reference (563 lines)
```

Total documentation: **4,512 lines** across 3 files
