# Email Auto-Draft Skills Implementation Plan

## Context

**Objective**: Create Claude Code skills for auto-drafting email replies using:
1. **Craftworks plugin framework** - Plugin development toolkit from https://github.com/gim-home/craftworks
2. **Power Automate HTTP Proxy** - Proxy endpoint that routes to Microsoft Agent 365 Mail MCP Server
3. **Claude Code** - Skills will be invoked via Claude Code CLI

**Current State**:
- Project directory: `C:\Users\jamesol\ClaudeCodePOCs\Email Auto-Draft`
- Cloned repositories:
  - `craftworks/` - Plugin ecosystem with craft, nexus, waves, probe, boost plugins
  - `workiqdatateam/` - Contains Power Platform Connector MCP Server (archived for reference)

**Architecture Evolution**:
- **Previous Approach**: Power Platform Connector MCP Server with complex authentication
  - Issues: 403 errors, Service Principal vs user-delegated token conflicts, Windows-only, complex config
- **Current Approach**: HTTP proxy via Power Automate
  - Benefits: No client-side auth, user-delegated credentials, cross-platform, simple configuration

**Strategy**: Create craftworks-based skills that use HTTP POST requests to Power Automate proxy endpoint, which routes to Microsoft Agent 365 Mail MCP server for Outlook operations.

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│ Claude Code CLI                                               │
│  - User invokes: /email-draft                                │
│  - Skill system loads and executes SKILL.md files            │
└────────────────┬─────────────────────────────────────────────┘
                 │
┌────────────────▼─────────────────────────────────────────────┐
│ Email Auto-Draft Plugin (Craftworks-based)                    │
│  ├── .claude-plugin/plugin.json     # Plugin manifest        │
│  ├── skills/                                                  │
│  │   └── email-draft/                # Main skill            │
│  │       └── SKILL.md                # Orchestration logic   │
│  └── HTTP-OPERATIONS.md              # HTTP operations ref   │
└────────────────┬─────────────────────────────────────────────┘
                 │ HTTP POST (curl via Bash tool)
┌────────────────▼─────────────────────────────────────────────┐
│ Power Automate HTTP Proxy                                     │
│  - Endpoint: https://12fdc4ede3054f63b1ee78a860dcc0.5e...    │
│  - Handles: User-delegated authentication                    │
│  - Routes: JSON messages to MCP server                       │
└────────────────┬─────────────────────────────────────────────┘
                 │ MCP Protocol (internal)
┌────────────────▼─────────────────────────────────────────────┐
│ Microsoft Agent 365 Mail MCP Server                           │
│  Operations via natural language messages:                    │
│  - searchMessages: List/search emails                        │
│  - getMessage: Retrieve full email content                   │
│  - createMessage: Create draft replies                       │
└────────────────┬─────────────────────────────────────────────┘
                 │ Microsoft Graph API (user-delegated)
┌────────────────▼─────────────────────────────────────────────┐
│ Microsoft 365 / Outlook Mailbox                               │
│  - User's email inbox, sent items, drafts                    │
└───────────────────────────────────────────────────────────────┘
```

## HTTP Operations

### Proxy Endpoint
```
https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI
```

### Request Format
All operations use HTTP POST with JSON body containing a "message" parameter:

```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "operation: natural language description"}'
```

### Three Core Operations

**1. List/Search Emails** (searchMessages):
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 10 unread emails from Inbox"}'
```

**Response**: JSON array of emails with `id`, `subject`, `from`, `receivedDateTime` fields

**2. Get Full Email Content** (getMessage):
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "getMessage: Get full email content for message ID {messageId}"}'
```

**Response**: JSON object with full email including `body.content`, `to`, `cc`, etc.

**3. Create Draft Reply** (createMessage):
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "createMessage: Create draft reply to {email} with subject \"{subject}\" and body \"{body}\""}'
```

**Response**: JSON object with draft `id` - draft appears in Outlook Drafts folder

## Implementation Approach

### Phase 1: Setup Plugin Structure (Craftworks-based)

**Create plugin directory structure**:
```
Email Auto-Draft/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── skills/
│   └── email-draft/             # Main email drafting skill
│       ├── SKILL.md            # Skill definition with workflow
│       └── outlook-ops.md      # HTTP operations reference
├── HTTP-OPERATIONS.md           # curl examples and testing
├── README.md                    # Setup and usage guide
└── craftworks/                  # Plugin framework (already cloned)
```

**Removed Components** (no longer needed):
- ❌ `.mcp.json` - No MCP server configuration
- ❌ `mcp-server/` directory - No executable to compile/deploy
- ❌ `MCP-TOOLS.md` - Replaced by HTTP-OPERATIONS.md

### Phase 2: Create Email Draft Skill

**File**: `skills/email-draft/SKILL.md`

**Purpose**: Orchestrate email auto-draft workflow using HTTP proxy to Microsoft Agent 365 Mail

**Workflow** (2-stage, simplified from previous 3-stage):

#### Stage 1: Retrieve Email (No connection setup needed!)
```markdown
1. List unread emails:
   Tool: Bash
   Command:
   curl -s -X POST "[PROXY_URL]" \
     -H "Content-Type: application/json" \
     -d '{"message":"searchMessages: Get top 10 unread emails from Inbox"}' \
     | jq '.'

2. User selects email from list

3. Get full email content:
   Tool: Bash
   Command:
   curl -s -X POST "[PROXY_URL]" \
     -H "Content-Type: application/json" \
     -d "{\"message\":\"getMessage: Get full email content for message ID $email_id\"}" \
     | jq '.'
```

#### Stage 2: Generate & Save Draft Reply
```markdown
4. Analyze email content:
   - Extract sender, subject, body
   - Identify key points to address
   - Determine appropriate tone

5. Generate draft reply:
   - Use Claude's generation to create reply text
   - Match sender's communication style
   - Address key points from original email

6. Create draft (NOT send):
   Tool: Bash
   Command:
   curl -s -X POST "[PROXY_URL]" \
     -H "Content-Type: application/json" \
     -d '{"message":"createMessage: Create draft reply to <email> with subject \"Re: <subject>\" and body \"<generated-reply>\""}' \
     | jq '.'

   CRITICAL: This creates a DRAFT in Outlook Drafts folder, does NOT send
```

**Key Features**:
- **Simplified workflow**: 2 stages instead of 3 (no connection setup)
- **Cross-platform**: Works on Windows, macOS, Linux (just HTTP calls)
- **No authentication**: Handled transparently by Power Automate flow
- **Direct tool usage**: Uses Bash tool for curl commands (native to Claude Code)

**Example Usage**:
```bash
claude
> /email-draft
# Claude will: list emails → user selects → retrieve full content → generate draft → save to Drafts
```

### Phase 3: Create Plugin Manifest

**File**: `.claude-plugin/plugin.json`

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

**Key Changes from v1.0.0**:
- ❌ Removed `mcpServers` reference (no MCP server needed)
- ✅ Added `platform` support for cross-platform compatibility
- ✅ Updated description to reflect HTTP proxy approach

### Phase 4: Create HTTP Operations Reference

**File**: `HTTP-OPERATIONS.md`

**Contents**:
1. **Overview**: HTTP proxy architecture and authentication model
2. **Proxy Endpoint**: Full URL with signature
3. **Request Format**: curl template with JSON body structure
4. **Operations**:
   - searchMessages: Parameters, examples, response format
   - getMessage: Parameters, examples, response format
   - createMessage: Parameters, examples, response format
5. **Testing**: curl examples with jq for JSON parsing
6. **Error Responses**: HTTP status codes and troubleshooting
7. **Tips**: Natural language message formatting, escaping quotes, testing with sample data

### Phase 5: Create Documentation

**File**: `README.md`

**Contents**:
1. **Overview**: Auto-draft email replies using HTTP proxy to Microsoft Agent 365 Mail
2. **Prerequisites**:
   - Any OS (Windows, macOS, Linux)
   - curl (pre-installed on most systems)
   - jq (optional, for JSON parsing)
   - Microsoft 365 account with Outlook access
3. **Installation**:
   ```bash
   cd "C:\Users\jamesol\ClaudeCodePOCs\Email Auto-Draft"
   claude plugin install .
   ```
4. **Configuration**:
   - ✅ **No configuration required!** Proxy URL is hardcoded in skill
   - Optional: Update proxy URL if signature expires (rare)
5. **Usage Examples**:
   ```bash
   claude
   > /email-draft
   # Guides through: list emails → select → generate draft → save to Drafts
   ```
6. **Architecture**: Simplified diagram (no MCP server on client)
7. **Troubleshooting**:
   - HTTP 403 Forbidden → Proxy signature expired
   - HTTP 404 Not Found → Email ID not found
   - HTTP 500 Server Error → Power Automate flow error
   - Connection timeout → Network issue or proxy unavailable

## Critical Files

### To Create in Plugin Root (`C:\Users\jamesol\ClaudeCodePOCs\Email Auto-Draft\`):
- `.claude-plugin/plugin.json` - Plugin manifest (v2.0.0)
- `skills/email-draft/SKILL.md` - Main email drafting skill (HTTP-based workflow)
- `skills/email-draft/outlook-ops.md` - HTTP operations reference
- `HTTP-OPERATIONS.md` - curl examples and testing guide
- `README.md` - Setup and usage documentation (simplified)
- `CONFIG-GUIDE.md` - Configuration guide (minimal, mostly "no config needed")

### Reference Files (Archived):
- `craftworks/` - Plugin framework reference
- `workiqdatateam/` - MCP server source (archived, not used)

## Design Principles

1. **Simplicity Over Flexibility**:
   - HTTP POST requests instead of MCP protocol
   - Hardcoded proxy URL (can be updated if needed)
   - No configuration files or authentication flows

2. **Cross-Platform Compatibility**:
   - Works on any OS with curl
   - No Windows-specific dependencies (MSAL/WAM)
   - No compiled executables to distribute

3. **Transparent Authentication**:
   - Power Automate flow handles all authentication
   - User-delegated credentials (no permission issues)
   - No token caching or refresh logic needed

4. **Native Claude Code Integration**:
   - Uses Bash tool for HTTP requests (built-in)
   - Uses Claude's generation for draft content
   - No additional tool abstractions needed

5. **Craftworks Ecosystem**:
   - Follows craftworks plugin structure conventions
   - Compatible with craft tooling for development
   - Can leverage waves, probe, nexus for project management

## Verification Plan

### 1. Test HTTP Proxy Connectivity
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message":"searchMessages: Get top 1 unread email from Inbox"}' \
  -w "\nHTTP Status: %{http_code}\n"
```

**Expected Output**:
- ✓ HTTP Status: 200
- ✓ JSON response with email array (or empty array if no unread emails)

### 2. Test Email Retrieval
```bash
# Get email ID
email_id=$(curl -s -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message":"searchMessages: Get top 1 unread email"}' \
  | jq -r '.emails[0].id')

# Get full content
curl -s -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d "{\"message\":\"getMessage: Get full email content for message ID $email_id\"}" \
  | jq '.email.body.content'
```

**Expected Output**:
- ✓ Email ID extracted successfully
- ✓ Full email body content displayed

### 3. Test Draft Creation
```bash
curl -s -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message":"createMessage: Create draft reply to test@example.com with subject \"Test Draft\" and body \"This is a test draft from HTTP proxy.\""}' \
  | jq '.draft'
```

**Expected Output**:
- ✓ Draft object with `id` field
- ✓ Draft appears in Outlook Drafts folder (NOT Sent Items)

### 4. Plugin Installation Test
```bash
cd "C:\Users\jamesol\ClaudeCodePOCs\Email Auto-Draft"
claude plugin install .
claude plugin list
```

**Expected Output**:
- ✓ email-auto-draft plugin listed
- ✓ 1 skill available: email-draft
- ✓ Version: 2.0.0

### 5. End-to-End Email Draft Test
**Scenario**: Draft reply to an unread email

**Steps**:
1. Invoke: `/email-draft`
2. Claude lists unread emails via searchMessages
3. Select an email to reply to
4. Claude retrieves full email via getMessage
5. Claude generates reply based on email content
6. Claude creates draft via createMessage
7. **VERIFY**: Draft in Outlook Drafts folder (not sent)

**Success Criteria**:
- ✓ All HTTP requests succeed (200 status)
- ✓ Email retrieved with full content
- ✓ Draft reply generated appropriately
- ✓ Draft saved to Outlook (not sent)
- ✓ End-to-end workflow completes in <20 seconds

## Key Design Decisions

### 1. Why HTTP Proxy vs. Direct MCP Server?
**Decision**: Use Power Automate HTTP proxy
**Rationale**:
- **Eliminates authentication complexity**: No MSAL, WAM, OAuth flows, or token caching
- **User-delegated credentials**: No 403 errors from Service Principal vs user token conflicts
- **Cross-platform**: Works on any OS, not Windows-only
- **Simpler troubleshooting**: Standard HTTP errors, can test with curl
- **No build/deploy**: No executable to compile or distribute

### 2. Why Bash Tool vs. Custom MCP Server?
**Decision**: Use Bash tool with curl commands
**Rationale**:
- **Native to Claude Code**: Bash tool is built-in, no abstraction needed
- **Debuggable**: Users can copy/paste curl commands for testing
- **Maintainable**: No stdio protocol, JSON-RPC, or tool registration
- **Simple**: HTTP POST is universal, no MCP protocol knowledge required

### 3. Why Hardcoded Proxy URL?
**Decision**: Hardcode proxy URL in skill, optional override in config
**Rationale**:
- **Simplicity**: No configuration required for most users
- **Stability**: Proxy URLs with signatures are long-lived (months/years)
- **Flexibility**: Can be updated if signature expires
- **Security**: URL signature provides access control

### 4. Why 2-Stage Workflow vs. 3-Stage?
**Decision**: Remove connection setup stage
**Rationale**:
- **No setup needed**: Power Automate flow handles authentication
- **Faster onboarding**: Users can start drafting immediately
- **Fewer errors**: No connection not found, OAuth failures, etc.

### 5. Why Natural Language Messages?
**Decision**: Use natural language in HTTP message body
**Rationale**:
- **Microsoft Agent 365 Mail API**: Uses natural language messages for operations
- **Intuitive**: Easy to understand what operation does
- **Flexible**: Can adjust parameters without changing schema

## Risk Mitigation

### Risk 1: Proxy URL Signature Expiry
**Impact**: HTTP 403 Forbidden errors
**Mitigation**:
- Document how to regenerate proxy URL in Power Automate
- Provide clear error message with fix instructions
- URL signatures typically last months/years

### Risk 2: Power Automate Flow Unavailable
**Impact**: HTTP timeouts or 500 errors
**Mitigation**:
- Document how to check flow status in Power Automate
- Provide fallback instructions for recreating flow
- Monitor flow run history for errors

### Risk 3: Email ID Not Found
**Impact**: HTTP 404 errors on getMessage
**Mitigation**:
- Validate email ID from searchMessages before calling getMessage
- Handle 404 gracefully with user-friendly message
- Suggest refreshing email list if stale

### Risk 4: Network Connectivity Issues
**Impact**: Connection timeouts
**Mitigation**:
- Set reasonable timeout in curl commands (30s)
- Retry logic for transient failures
- Clear error messages distinguishing network vs API errors

### Risk 5: Draft Creation Confusion
**Impact**: User thinks draft was sent
**Mitigation**:
- **Clear messaging**: "Draft saved to Drafts folder (not sent)"
- **Verification step**: Prompt user to check Outlook Drafts
- **Documentation**: Emphasize createMessage = draft, not send

## Success Metrics

1. **Proxy Connectivity**: HTTP 200 responses from all 3 operations
2. **Plugin Installation**: Plugin installs successfully on Windows/macOS/Linux
3. **Skill Execution**: `/email-draft` skill runs end-to-end successfully
4. **Email Operations**: Can list, retrieve, and draft emails via HTTP proxy
5. **Performance**: End-to-end workflow completes in <20 seconds (vs 50s+ with MCP)
6. **Simplicity**: Zero configuration required for first-time users

## Comparison: MCP vs HTTP Proxy

| Aspect | MCP Server (v1.0) | HTTP Proxy (v2.0) |
|--------|-------------------|-------------------|
| **Authentication** | MSAL/WAM + Agent Identity | Handled by Power Automate |
| **Configuration** | Tenant ID, Environment ID, App IDs | None (proxy URL hardcoded) |
| **Platform Support** | Windows only | Windows, macOS, Linux |
| **Dependencies** | .NET 8.0, C# executable | curl (pre-installed) |
| **Build Process** | dotnet build, copy exe | No build needed |
| **Troubleshooting** | MCP protocol, token cache, 403 errors | Standard HTTP errors |
| **Performance** | 50s+ (MCP overhead) | <20s (direct HTTP) |
| **Setup Time** | 30-60 minutes | <5 minutes |

## Next Steps After Implementation

1. **Test with Real Mailbox**: Validate with actual unread emails
2. **Performance Monitoring**: Track HTTP response times
3. **Error Handling**: Improve error messages based on real usage
4. **Documentation**: Create quick start video, troubleshooting FAQ
5. **Extend Operations**: Add searchMessages filters (sender, date range, etc.)
6. **Multi-Draft Support**: Process multiple emails in batch
7. **Integration**: Combine with other craft skills (waves for email triage)

## Implementation Timeline

**Estimated: 1-2 hours** (vs 3-4 hours with MCP approach)

| Phase | Task | Time |
|-------|------|------|
| **Phase 1** | Setup plugin directory structure | 10 min |
| **Phase 2** | Create email-draft skill with HTTP workflow | 30 min |
| **Phase 3** | Create plugin manifest (v2.0.0) | 5 min |
| **Phase 4** | Create HTTP-OPERATIONS.md reference | 20 min |
| **Phase 5** | Write README documentation | 20 min |
| **Testing** | HTTP proxy connectivity + end-to-end | 20 min |
| **Polish** | Error handling, documentation fixes | 15 min |

---

## Summary

This plan creates a Claude Code plugin that enables email auto-drafting by:
1. Using Power Automate HTTP proxy (eliminates client-side authentication)
2. Using Craftworks plugin structure (ecosystem compatibility)
3. Using Bash tool with curl (native to Claude Code, cross-platform)
4. Simplifying to 2-stage workflow (no connection setup needed)

**Key Innovation**: Instead of managing MCP server complexity with authentication, tokens, and Windows dependencies, we leverage Power Automate as an authentication-handling proxy. This reduces configuration to zero, supports all platforms, and simplifies debugging to standard HTTP troubleshooting.

**Lessons Learned from v1.0 (MCP approach)**:
- Service Principal tokens cannot access user-delegated Office 365 connections (403 errors)
- MSAL/WAM authentication adds significant complexity and Windows dependency
- MCP protocol adds abstraction layer that complicates debugging
- HTTP proxy approach eliminates all these issues while maintaining full functionality
