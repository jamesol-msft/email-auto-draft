# Email Auto-Draft Plugin - Architecture Documentation

**Project**: Email Auto-Draft
**Wave**: 01+power-platform-mcp-setup
**Role**: Software Architect
**Date**: 2026-02-16
**Status**: Planning Complete

---

## Executive Summary

This document provides the technical architecture for the Email Auto-Draft plugin, a Claude Code plugin that enables automated email reply drafting using Power Platform's Office 365 Outlook connector via Model Context Protocol (MCP).

**Key Architectural Decisions**:
1. **Generic Power Platform Integration** - Leverage existing C# MCP server for extensibility to 1000+ connectors
2. **Simple Plugin Structure** - Single orchestration skill for maintainability
3. **Flexible Authentication** - Support both interactive (MSAL/WAM) and agent identity authentication
4. **Craftworks Compliance** - Follow Anthropic Agent Skills specification via craftworks framework

---

## System Architecture

### High-Level Component View

```
┌──────────────────────────────────────────────────────────────┐
│ Claude Code CLI (User Interface)                              │
│  • User invokes: /email-draft                                │
│  • Skill system loads SKILL.md files                         │
│  • MCP protocol client built-in                              │
└────────────────┬─────────────────────────────────────────────┘
                 │ Skill Orchestration
┌────────────────▼─────────────────────────────────────────────┐
│ Email Auto-Draft Plugin (Craftworks-based)                    │
│  ├── .claude-plugin/plugin.json     # Plugin manifest        │
│  ├── skills/email-draft/            # Main skill             │
│  │   └── SKILL.md                  # Orchestration workflow  │
│  └── .mcp.json                       # MCP server config     │
└────────────────┬─────────────────────────────────────────────┘
                 │ MCP Protocol (stdio JSON-RPC)
┌────────────────▼─────────────────────────────────────────────┐
│ PowerPlatformConnectorSkill.exe (MCP Server)                  │
│  Runtime: .NET 8.0                                            │
│  Protocol: MCP 1.0 (stdio-based JSON-RPC)                     │
│  Tools Exposed:                                               │
│  1. Find-PP-Connection-by-connectorName                       │
│  2. Create-PP-Connection-by-connectorName                     │
│  3. List-PP-Connectors                                        │
│  4. Get-PP-Connector-Operations                               │
│  5. Invoke-PP-Connector-Action                                │
└────────────────┬─────────────────────────────────────────────┘
                 │ Power Platform APIs
┌────────────────▼─────────────────────────────────────────────┐
│ Power Platform Connectors                                     │
│  └── Office 365 Outlook Connector                            │
│      • GetEmailsV3 - List/query emails from mailbox          │
│      • GetEmailV2 - Retrieve full email content by ID        │
│      • DraftEmail - Create email draft (NOT send)            │
└────────────────┬─────────────────────────────────────────────┘
                 │ Microsoft Graph API / Exchange
┌────────────────▼─────────────────────────────────────────────┐
│ Microsoft 365 / Outlook Mailbox                               │
│  • User's email inbox, sent items, drafts                    │
└───────────────────────────────────────────────────────────────┘
```

---

## Technical Design

### 1. Plugin Structure

```
Email Auto-Draft/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest (Phase 5)
├── skills/
│   └── email-draft/             # Main skill (Phase 4)
│       ├── SKILL.md            # Orchestration workflow
│       └── outlook-ops.md      # Connector operations reference
├── .mcp.json                    # MCP server configuration (Phase 3)
├── mcp-server/                  # Compiled MCP server (Phase 2)
│   ├── PowerPlatformConnectorSkill.exe
│   └── *.dll dependencies
├── README.md                    # Documentation (Phase 6)
├── context/craft/               # Craftworks project structure
│   └── email-auto-draft/
│       └── 01+power-platform-mcp-setup/
│           ├── pulses/
│           │   ├── 01+planning.md
│           │   ├── 02+build-mcp-server.md
│           │   ├── 03+configure-mcp.md
│           │   ├── 04+create-email-skill.md
│           │   ├── 05+test-integration.md
│           │   └── 06+write-documentation.md
│           └── ARCHITECTURE.md  # This document
├── craftworks/                  # (already exists - reference only)
└── workiqdatateam/              # (already exists - MCP server source)
```

### 2. MCP Server Architecture

**PowerPlatformConnectorSkill.exe** - C# MCP Server

**Key Characteristics**:
- **Runtime**: .NET 8.0
- **Protocol**: MCP 1.0 (Model Context Protocol)
- **Communication**: stdio-based JSON-RPC
- **Authentication**: MSAL with Windows Authentication Broker (WAM)
- **Token Cache**: `%LOCALAPPDATA%\PowerPlatformConnectorSkill\authCache`
- **Multi-Cloud Support**: Public, GCC, DoD, China

**Tools Provided** (5 total):

1. **Find-PP-Connection-by-connectorName**
   - Purpose: Find existing Power Platform connections
   - Input: `{ "connectorName": "shared_office365" }`
   - Output: Connection ID or empty if not found

2. **Create-PP-Connection-by-connectorName**
   - Purpose: Create new Power Platform connection
   - Input: `{ "connectorName": "shared_office365", "displayName": "My Outlook" }`
   - Output: Connection ID (triggers OAuth flow)
   - Side Effect: Opens browser for Azure AD consent

3. **List-PP-Connectors**
   - Purpose: List available Power Platform connectors
   - Input: None
   - Output: Array of connector metadata

4. **Get-PP-Connector-Operations**
   - Purpose: Get operations from connector's swagger definition
   - Input: `{ "connectorName": "shared_office365" }`
   - Output: Array of operation definitions with parameters

5. **Invoke-PP-Connector-Action**
   - Purpose: Execute any Power Platform connector operation
   - Input: `{ "connectionId": "...", "connectorName": "...", "operationId": "...", "parameters": {...} }`
   - Output: Operation result (varies by operation)

**Parameter Routing Strategy** (Swagger-based):
- Reads operation definition from connector's swagger
- Routes parameters to query string (GET) or body (POST) based on swagger spec
- Fallback to method-based routing if swagger unavailable

### 3. Email-Draft Skill Workflow

**File**: `skills/email-draft/SKILL.md`

**3-Stage Orchestration**:

#### Stage 1: Setup Outlook Connection
```
Goal: Ensure valid Power Platform connection to Office 365 Outlook
Steps:
1. Call Find-PP-Connection-by-connectorName("shared_office365")
2. If connection exists → Cache connection ID, proceed to Stage 2
3. If connection missing → Call Create-PP-Connection-by-connectorName
   - Triggers OAuth browser flow
   - User grants consent to Outlook access
   - Connection ID returned and cached
   - Proceed to Stage 2
Error Handling:
- OAuth failure → Clear instructions to retry
- Connection not authorized → Re-authentication prompt
```

#### Stage 2: Retrieve Email
```
Goal: List unread emails and retrieve selected email content
Steps:
1. Call Get-PP-Connector-Operations("shared_office365")
   - Verify ListEmails and GetEmail operations available
2. Call Invoke-PP-Connector-Action with ListEmails
   Parameters: {
     "folderPath": "Inbox",
     "filter": "isRead eq false",
     "top": 10
   }
3. Present email list to user (subject, sender, preview)
4. User selects email to reply to
5. Call Invoke-PP-Connector-Action with GetEmail
   Parameters: {
     "messageId": "<selected-email-id>"
   }
6. Extract full email content: sender, subject, body, recipients
Error Handling:
- No unread emails → Suggest different filter or folder
- Email not found → Refresh list and retry
```

#### Stage 3: Generate & Send Reply
```
Goal: Use Claude to generate reply and send via Outlook
Steps:
1. Analyze email content:
   - Identify sender and original subject
   - Extract key points requiring response
   - Determine appropriate tone (formal/casual)
2. Generate reply using Claude's generation:
   - Match sender's communication style
   - Address all key points from original email
   - Include professional greeting/closing
3. Present draft to user for review/modification
4. Call Invoke-PP-Connector-Action with SendEmailV2
   Parameters: {
     "emailMessage": {
       "To": "<original-sender>",
       "Subject": "Re: <original-subject>",
       "Body": "<generated-reply>",
       "Importance": "Normal"
     }
   }
5. Confirm reply sent successfully
Error Handling:
- Send failure → Offer to save as draft instead
- Invalid recipient → Verify email address and retry
```

### 4. Data Flow Sequence

```
User: /email-draft
  ↓
[STAGE 1: Setup Connection]
SKILL.md → MCP: Find-PP-Connection-by-connectorName("shared_office365")
         → Response: Connection ID or empty
         → If empty: Create-PP-Connection (OAuth browser flow)
         → Connection ID cached
  ↓
[STAGE 2: Retrieve Email]
SKILL.md → MCP: Invoke-PP-Connector-Action("ListEmails", filter: unread)
         → Response: Array of email summaries
         → User selects email from list
         → MCP: Invoke-PP-Connector-Action("GetEmail", messageId: selected)
         → Response: Full email content (sender, subject, body)
  ↓
[STAGE 3: Generate Reply]
SKILL.md → Claude analyzes email content
         → Claude generates draft reply
         → User reviews/modifies draft
         → MCP: Invoke-PP-Connector-Action("SendEmailV2", To/Subject/Body)
         → Response: Message sent confirmation
  ↓
User: Draft reply sent ✓
```

---

## Authentication Architecture

### Interactive Authentication (MSAL/WAM)

**Default Mode** for development and testing:

```
User → Claude Code → MCP Server (PowerPlatformConnectorSkill.exe)
         ↓
     MSAL Library
         ↓
  Windows Authentication Broker (WAM)
         ↓
  Browser opens for Azure AD login
         ↓
  User enters credentials
         ↓
  OAuth consent granted
         ↓
  Access token returned
         ↓
  Token cached locally:
  %LOCALAPPDATA%\PowerPlatformConnectorSkill\authCache
```

**Token Management**:
- Tokens cached with 5-minute buffer before expiry
- Automatic refresh on expiry (no user interaction)
- Re-authentication prompt if refresh fails
- Token cache encrypted by Windows OS

### Agent Identity Authentication

**Production Mode** for non-interactive automation:

**Configuration** (in .mcp.json):
```json
"args": [
  "--TenantId", "YOUR_TENANT_ID",
  "--EnvironmentId", "YOUR_ENVIRONMENT_ID",
  "--AgentBlueprintClientId", "BLUEPRINT_APP_ID",
  "--AgentIdentityClientId", "AGENT_IDENTITY_APP_ID",
  "--AgentUserObjectId", "AGENT_USER_OBJECT_ID",
  "--AgentClientSecret", "SECRET"
]
```

**Flow**:
```
MCP Server → Azure AD Token Endpoint
           → Client Credentials Flow (no user interaction)
           → Access token for service principal
           → Token automatically refreshed
```

---

## Configuration Management

### .mcp.json (MCP Server Configuration)

```json
{
  "power-platform-outlook": {
    "command": "${CLAUDE_PLUGIN_ROOT}/mcp-server/PowerPlatformConnectorSkill.exe",
    "args": [
      "--TenantId", "YOUR_TENANT_ID",
      "--EnvironmentId", "YOUR_ENVIRONMENT_ID",
      "--CloudType", "Public"
    ]
  }
}
```

**Configuration Parameters**:
- `TenantId` - Azure AD Tenant ID (organization identifier)
- `EnvironmentId` - Power Platform Environment ID
- `CloudType` - One of: Public, GCC, DoD, China
- `${CLAUDE_PLUGIN_ROOT}` - Portable path resolved by Claude Code

**Multi-Cloud Support**:
| Cloud Type | Use Case | Azure AD Endpoint |
|------------|----------|-------------------|
| Public | Commercial organizations | login.microsoftonline.com |
| GCC | US Government Community Cloud | login.microsoftonline.com |
| DoD | US Department of Defense | login.microsoftonline.us |
| China | Microsoft Azure China | login.chinacloudapi.cn |

### plugin.json (Plugin Manifest)

```json
{
  "name": "email-auto-draft",
  "version": "1.0.0",
  "description": "Auto-draft email replies using Power Platform Outlook connector",
  "author": {
    "name": "James Oleinik",
    "email": "james.oleinik@microsoft.com"
  },
  "license": "MIT",
  "skills": "./skills/",
  "mcpServers": "./.mcp.json"
}
```

---

## Build Architecture

### MCP Server Build Process

**Source Location**: `workiqdatateam/poc/PowerPlatformConnectorSkill/`

**Build Commands**:
```bash
cd workiqdatateam/poc/PowerPlatformConnectorSkill
dotnet restore
dotnet build -c Release
```

**Build Output**:
- Primary: `bin/Release/net8.0/PowerPlatformConnectorSkill.exe`
- Dependencies (must copy with executable):
  - `Microsoft.Identity.Client.dll` (MSAL)
  - `Newtonsoft.Json.dll` (JSON serialization)
  - `System.Text.Json.dll` (JSON parsing)
  - Various Power Platform SDK DLLs

**Deployment**:
```bash
# Copy executable and dependencies to plugin
mkdir -p "../../../mcp-server"
cp -r bin/Release/net8.0/* "../../../mcp-server/"
```

**Build Prerequisites**:
- .NET 8.0 SDK installed
- NuGet package restore enabled
- Windows 10/11 (for MSAL/WAM support)

---

## Security Architecture

### Authentication & Authorization

**Azure AD Integration**:
- OAuth 2.0 authorization code flow with PKCE
- Azure AD Conditional Access policies supported
- Multi-Factor Authentication (MFA) enforced if configured
- Single Sign-On (SSO) via Windows Authentication Broker

**Token Security**:
- Tokens never exposed in skill code or logs
- Token cache encrypted at OS level
- 5-minute buffer before token expiry (automatic refresh)
- Secure storage: `%LOCALAPPDATA%\PowerPlatformConnectorSkill\authCache`

**Least Privilege Principle**:
- Connection scoped to user's permissions
- No elevated privileges required
- User can only access their own emails
- Admin consent not required for Outlook access

### Data Privacy

**Email Content Handling**:
- Email content processed locally by Claude Code
- No email data sent to external servers (except Microsoft's own APIs)
- Generated replies reviewed by user before sending
- No email content logged or cached by plugin
- Email data in memory only during skill execution

**Secrets Management**:
- TenantId and EnvironmentId are NOT secrets (organization identifiers)
- OAuth tokens managed exclusively by MSAL library
- User credentials never handled by plugin code
- Connection IDs are user-scoped (not shared)

**Compliance**:
- GDPR compliant (no data stored outside Microsoft ecosystem)
- No PII logged or transmitted to third parties
- User has full control over email access (revocable via Azure AD)

### Threat Model

| Threat | Mitigation |
|--------|------------|
| Token theft | OS-encrypted token cache, automatic expiry |
| Unauthorized access | Azure AD authentication, user consent required |
| Man-in-the-middle | HTTPS for all API calls, certificate pinning |
| Credential leakage | No passwords stored, OAuth tokens only |
| Privilege escalation | User-scoped connections, no admin privileges |

---

## Scalability & Performance

### Performance Targets

| Metric | Target | Rationale |
|--------|--------|-----------|
| End-to-end workflow | <3 minutes | User experience threshold |
| MCP tool invocation | <2 seconds | Network latency tolerance |
| Email list retrieval | <5 seconds | Outlook API response time |
| Full email retrieval | <3 seconds | Typical email size |
| Draft generation | <10 seconds | Claude generation time |
| Send email operation | <5 seconds | Outlook API response time |

### Scalability Considerations

**Current Design** (Single User):
- Interactive authentication (one user per machine)
- Token cache per user profile
- No concurrent operation limit
- Suitable for: Individual developers, personal use

**Future Scaling** (Multi-User/Production):
- Agent Identity for service principal authentication
- Connection pooling for multiple concurrent operations
- Rate limiting per Microsoft Graph API quotas
- Batch operations for bulk email processing
- Suitable for: Automation, shared environments

### Rate Limiting

**Microsoft Graph API Limits**:
- Per-user throttling: 10,000 requests per 10 minutes
- Per-tenant throttling: Variable based on organization size
- Retry-After header respected automatically

**Mitigation Strategies**:
- Exponential backoff on 429 (Too Many Requests) errors
- Cache frequently-accessed data (connection IDs)
- Batch operations where possible (future enhancement)
- Monitor throttling metrics in logs

---

## Error Handling & Resilience

### Error Categories

**1. Authentication Errors**
- Scenario: Token expired, invalid credentials, MFA required
- Detection: HTTP 401 Unauthorized
- Recovery: Re-prompt for interactive authentication
- User Message: "Authentication expired. Please sign in again."

**2. Authorization Errors**
- Scenario: User lacks permission to access mailbox
- Detection: HTTP 403 Forbidden
- Recovery: Request admin consent or use different account
- User Message: "You don't have permission to access this mailbox. Contact your administrator."

**3. Connection Errors**
- Scenario: Power Platform connection not found
- Detection: Find-PP-Connection returns empty
- Recovery: Auto-trigger Create-PP-Connection (OAuth flow)
- User Message: "Setting up Outlook connection. Please sign in when prompted."

**4. Network Errors**
- Scenario: Timeout, DNS failure, network unreachable
- Detection: Socket exceptions, HTTP timeout
- Recovery: Retry with exponential backoff (3 attempts)
- User Message: "Network error. Retrying..."

**5. API Errors**
- Scenario: Invalid operation, malformed request, server error
- Detection: HTTP 4xx/5xx
- Recovery: Log error details, suggest troubleshooting steps
- User Message: "Operation failed: [error message]. Check logs for details."

### Retry Strategy

```
Attempt 1: Immediate
Attempt 2: 2 seconds delay
Attempt 3: 4 seconds delay
Attempt 4: Give up, report error
```

### Logging Architecture

**Log Levels**:
- ERROR: Authentication failures, API errors
- WARN: Retries, fallback routing
- INFO: Tool invocations, operation completions
- DEBUG: Full request/response payloads (disabled by default)

**Log Locations**:
- MCP Server: `%LOCALAPPDATA%\PowerPlatformConnectorSkill\logs\`
- Skill Execution: Claude Code session logs

---

## Testing Strategy

### Unit Testing

**Scope**: N/A - Using pre-built MCP server
**Rationale**: MCP server is a black box; testing focuses on integration

### Integration Testing

**Scenario 1: MCP Server Connectivity**
- Test: Start MCP server, send `tools/list` request
- Expected: 5 tools returned (Find-PP-Connection, Create-PP-Connection, etc.)
- Priority: P0 (critical path)

**Scenario 2: Find Outlook Connection**
- Test: Call Find-PP-Connection-by-connectorName("shared_office365")
- Expected: Connection ID or empty (both valid)
- Priority: P0 (critical path)

**Scenario 3: Create Outlook Connection**
- Test: Call Create-PP-Connection (first-time authentication)
- Expected: OAuth browser opens, connection ID returned
- Priority: P0 (critical path)

**Scenario 4: List Connector Operations**
- Test: Call Get-PP-Connector-Operations("shared_office365")
- Expected: Array includes ListEmails, GetEmail, SendEmailV2
- Priority: P0 (critical path)

### End-to-End Testing

**Scenario 1: Full Email Workflow**
- Steps:
  1. Invoke `/email-draft` skill
  2. System finds/creates Outlook connection
  3. System lists unread emails
  4. User selects email to reply to
  5. System retrieves full email content
  6. Claude generates reply
  7. System sends draft reply
- Expected: Reply appears in Sent Items folder
- Priority: P0 (critical path)

**Scenario 2: Error Handling**
- Test: Disconnect network during Stage 2
- Expected: Graceful retry with user-friendly message
- Priority: P1 (error path)

**Scenario 3: Token Expiry**
- Test: Wait for token expiry (or force expiry)
- Expected: Automatic refresh without user interaction
- Priority: P1 (resilience)

### Manual Testing Checklist

```
[ ] MCP server builds without errors
[ ] MCP server responds to tools/list
[ ] Interactive authentication completes successfully
[ ] Token cached at correct location
[ ] Plugin installs via `claude plugin install .`
[ ] Plugin shows in `claude plugin list`
[ ] /email-draft skill accessible in Claude Code
[ ] Outlook connection found (or created)
[ ] Unread emails listed correctly
[ ] Selected email retrieved with full content
[ ] Generated reply matches email context
[ ] Draft reply sent successfully
[ ] Reply appears in Sent Items folder
[ ] End-to-end workflow completes in <3 minutes
```

---

## Monitoring & Observability

### Key Metrics to Track

**Availability Metrics**:
- MCP server uptime (should be 100% when plugin active)
- Authentication success rate (target: >99%)
- Email operation success rate (target: >95%)

**Performance Metrics**:
- End-to-end workflow duration (target: <3 minutes)
- MCP tool invocation latency (target: <2 seconds)
- Email retrieval time (target: <3 seconds)

**Usage Metrics**:
- Total email drafts created
- Success vs. failure rate
- Most common error types
- Token refresh frequency

### Logging Strategy

**What to Log**:
- Tool invocations with parameters (sanitized)
- Authentication events (success/failure)
- API errors with error codes
- Performance timings for each operation

**What NOT to Log**:
- OAuth tokens or secrets
- Full email content (privacy concern)
- User credentials
- Connection IDs (may be sensitive)

---

## Deployment Architecture

### Local Development

**Prerequisites**:
- Windows 10/11
- .NET 8.0 SDK
- Claude Code CLI installed
- Microsoft 365 account

**Installation Steps**:
```bash
# 1. Build MCP server
cd workiqdatateam/poc/PowerPlatformConnectorSkill
dotnet build -c Release

# 2. Copy to plugin directory
mkdir -p "../../../mcp-server"
cp -r bin/Release/net8.0/* "../../../mcp-server/"

# 3. Configure plugin
# Edit .mcp.json with TenantId and EnvironmentId

# 4. Install plugin
cd ../../..
claude plugin install .

# 5. Verify installation
claude plugin list
```

### Production Deployment

**Additional Requirements**:
- Agent Identity configuration (Entra service principal)
- Azure AD app registrations (blueprint + agent identity)
- Environment-specific configuration files
- Automated token refresh mechanism

**Deployment Strategy**:
- Version control for .mcp.json templates
- Separate configuration per environment (dev/staging/prod)
- Automated build and deployment pipeline
- Health checks and monitoring

---

## Extensibility & Future Enhancements

### Near-Term Enhancements (Phases 7-9)

**Phase 7: Additional Email Operations**
- Mark emails as read/unread
- Move emails to folders
- Delete emails
- Flag emails for follow-up

**Phase 8: Advanced Reply Generation**
- Email template library
- Tone customization (formal/casual/friendly)
- Multi-language support
- Attachment handling

**Phase 9: Performance Optimization**
- Connection pooling
- Batch email operations
- Response caching
- Background email monitoring

### Long-Term Vision

**Multi-Connector Support**:
- OneDrive: Save email attachments to cloud storage
- SharePoint: File emails to document libraries
- Teams: Send email summaries to Teams channels
- OneNote: Create notes from email content

**AI-Powered Features**:
- Smart email prioritization
- Auto-categorization of emails
- Meeting extraction and calendar integration
- Follow-up reminders based on email content

**Enterprise Features**:
- Multi-mailbox support (shared mailboxes)
- Email templates and policies
- Compliance and retention rules
- Advanced security controls (DLP, encryption)

---

## Risks & Mitigation Strategies

### Technical Risks

**Risk 1: MCP Server Build Failure**
- **Impact**: Critical - Cannot use plugin without MCP server
- **Likelihood**: Medium - C# project with multiple dependencies
- **Mitigation**:
  - Verify .NET 8.0 SDK before build
  - Check NuGet package restore
  - Document all build prerequisites
  - Provide pre-built executable as fallback

**Risk 2: Authentication Token Expiry**
- **Impact**: Medium - MCP server fails mid-operation
- **Likelihood**: Low - MSAL handles refresh automatically
- **Mitigation**:
  - 5-minute buffer on cached tokens
  - Automatic token refresh
  - Re-prompt for auth if refresh fails
  - Clear error messages with re-auth instructions

**Risk 3: Power Platform API Rate Limiting**
- **Impact**: Medium - Operations throttled or rejected
- **Likelihood**: Low - Typical usage under limits
- **Mitigation**:
  - Respect Retry-After headers
  - Exponential backoff on 429 errors
  - Monitor rate limit metrics
  - Batch operations where possible

### Operational Risks

**Risk 4: User Lacks Required Permissions**
- **Impact**: High - Cannot authenticate or access mailbox
- **Likelihood**: Medium - Depends on organization setup
- **Mitigation**:
  - Document prerequisites clearly
  - Provide troubleshooting guide
  - Clear error messages for permission issues
  - Link to Microsoft documentation

**Risk 5: Swagger Operation Not Found**
- **Impact**: Low - Fallback to method-based routing
- **Likelihood**: Low - Office 365 connector well-established
- **Mitigation**:
  - Fallback routing strategy implemented
  - Document known operations
  - Log warnings but continue execution
  - Include operation discovery tool

---

## Rollback Plan

### Rollback Procedure

**If plugin causes issues or doesn't work as expected**:

```bash
# 1. Uninstall plugin
claude plugin uninstall email-auto-draft

# 2. Remove plugin files
rm -rf ".claude-plugin"
rm -rf "skills"
rm ".mcp.json"
rm -rf "mcp-server"

# 3. Clean authentication cache
rm -rf "%LOCALAPPDATA%\PowerPlatformConnectorSkill\authCache"

# 4. Verify Claude Code still functional
claude plugin list
# Should not show email-auto-draft

# 5. Document issues for debugging
# Create issue report with:
# - Error messages
# - Build logs
# - Authentication logs
# - Steps to reproduce
```

**Rollback Decision Criteria**:
- MCP server fails to build
- Authentication fails repeatedly
- Critical security vulnerability discovered
- Performance unacceptable (>5 minutes per workflow)
- Data integrity issues (emails corrupted/lost)

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **MCP** | Model Context Protocol - Standard protocol for LLM tool integration |
| **MSAL** | Microsoft Authentication Library - OAuth library for Azure AD |
| **WAM** | Windows Authentication Broker - OS-level authentication service |
| **Agent Identity** | Service principal authentication for non-interactive scenarios |
| **Swagger** | OpenAPI specification for REST APIs (used by Power Platform connectors) |
| **Craftworks** | Plugin framework for Claude Code plugins |
| **Power Platform** | Microsoft low-code platform with 1000+ connectors |
| **stdio** | Standard input/output - Communication method for MCP servers |
| **JSON-RPC** | Remote procedure call protocol using JSON encoding |

---

## Appendix B: Reference Documentation

**Craftworks**:
- Repository: https://github.com/gim-home/craftworks
- Plugin Guide: `craftworks/docs/GETTING-STARTED.md`

**Power Platform Connector MCP Server**:
- Source: `workiqdatateam/poc/PowerPlatformConnectorSkill/`
- Documentation: `workiqdatateam/poc/PowerPlatformConnectorSkill/README.md`
- Architecture: `workiqdatateam/poc/PowerPlatformConnectorSkill/SPEC.md`

**Model Context Protocol**:
- Specification: https://spec.modelcontextprotocol.io/
- Version: MCP 1.0

**Microsoft Documentation**:
- Power Platform Connectors: https://learn.microsoft.com/connectors/
- Office 365 Outlook Connector: https://learn.microsoft.com/connectors/office365/
- Microsoft Graph API: https://learn.microsoft.com/graph/
- MSAL Authentication: https://learn.microsoft.com/azure/active-directory/develop/msal-overview

---

## Appendix C: Configuration Examples

### .mcp.json - Interactive Authentication (Default)
```json
{
  "power-platform-outlook": {
    "command": "${CLAUDE_PLUGIN_ROOT}/mcp-server/PowerPlatformConnectorSkill.exe",
    "args": [
      "--TenantId", "72f988bf-86f1-41af-91ab-2d7cd011db47",
      "--EnvironmentId", "Default-00000000-0000-0000-0000-000000000000",
      "--CloudType", "Public"
    ]
  }
}
```

### .mcp.json - Agent Identity (Production)
```json
{
  "power-platform-outlook": {
    "command": "${CLAUDE_PLUGIN_ROOT}/mcp-server/PowerPlatformConnectorSkill.exe",
    "args": [
      "--TenantId", "72f988bf-86f1-41af-91ab-2d7cd011db47",
      "--EnvironmentId", "Default-00000000-0000-0000-0000-000000000000",
      "--CloudType", "Public",
      "--AgentBlueprintClientId", "12345678-1234-1234-1234-123456789012",
      "--AgentIdentityClientId", "87654321-4321-4321-4321-210987654321",
      "--AgentUserObjectId", "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
    ],
    "env": {
      "AGENT_CLIENT_SECRET": "${SECRET_FROM_ENV}"
    }
  }
}
```

### plugin.json - Plugin Manifest
```json
{
  "name": "email-auto-draft",
  "version": "1.0.0",
  "description": "Auto-draft email replies using Power Platform Outlook connector",
  "author": {
    "name": "James Oleinik",
    "email": "james.oleinik@microsoft.com"
  },
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/yourusername/email-auto-draft"
  },
  "keywords": [
    "email",
    "outlook",
    "power-platform",
    "automation",
    "mcp"
  ],
  "skills": "./skills/",
  "mcpServers": "./.mcp.json",
  "engines": {
    "claude-code": ">=1.0.0"
  }
}
```

---

**Document Version**: 1.0
**Last Updated**: 2026-02-16
**Approved By**: Software Architect (Planning Phase)
