# Pulse 1: Planning

**Stage**: planning | **Role**: architect | **Status**: completed

## Objective

**ARCHITECTURE CHANGE**: Refactored from MCP-based approach to HTTP proxy approach based on updated email-autodraft-plan.md (v2.0). Build email-draft skill using Power Automate HTTP proxy that routes to Microsoft Agent 365 Mail MCP server. This eliminates client-side authentication complexity while maintaining full functionality.

**Key Changes from v1.0 (MCP)**:
- ❌ No MCP server to build (PowerPlatformConnectorSkill.exe)
- ❌ No .mcp.json configuration
- ❌ No MSAL/WAM authentication
- ❌ No Windows-only dependency
- ✅ Simple HTTP POST requests via curl (cross-platform)
- ✅ Zero configuration (proxy URL hardcoded)
- ✅ 2-stage workflow (was 3-stage with connection setup)
- ✅ Performance improvement: <20s (was 50s+ with MCP)

## Tasks

- [x] Review updated email-autodraft-plan.md for HTTP proxy architecture
- [x] Complete all sections below (reviewers check these)
- [x] Validate tech stack matches project configuration
- [x] Define outcome-focused success metrics
- [x] Specify accessibility requirements (N/A for skill-only)
- [x] Break down into implementation pulses

---

## 1. User Value

**Target User**: Developers and end users who need to auto-draft email replies

**Problem Statement**: Manually drafting email responses is time-consuming and repetitive. Users need an intelligent assistant that can read emails, understand context, and generate appropriate draft replies that match their communication style.

**Value Proposition**: This plugin enables users to auto-draft email replies with a single command (/email-draft), using HTTP proxy to Microsoft Agent 365 Mail MCP server for Outlook operations. The system orchestrates: email search → content retrieval → AI-generated reply → **draft saved to Outlook Drafts folder** (user can review and send manually from Outlook).

**CRITICAL REQUIREMENT**: The plugin **SAVES DRAFTS ONLY** - it does NOT automatically send emails. Users must manually review and send drafts from their Outlook client. This ensures user control and prevents accidental email sends.

**Simplification vs v1.0**: No MCP server setup, no OAuth flows, no token caching - just HTTP calls.

---

## 2. Success Metrics

_Metrics should measure USER OUTCOMES, not just feature completion._

| Metric | Target | How Measured |
|--------|--------|--------------|
| HTTP proxy connectivity | 100% | Test with curl commands |
| Email retrieval success rate | >95% | Test with real Outlook mailbox |
| End-to-end workflow completion | <20 seconds | Time from /email-draft to draft saved in Outlook |
| Plugin installation success | 100% | Plugin shows in Claude Code plugin list |
| Cross-platform compatibility | 100% | Works on Windows, macOS, Linux |
| Zero-config experience | 100% | No user configuration required |

---

## 3. Scope

### In Scope
- Create email-draft skill with 2-stage workflow (Stage 1 changed)
- Use HTTP POST via Bash tool for all operations
- Create .claude-plugin/plugin.json manifest (v2.0.0)
- Write README with simplified setup (no MCP server)
- Create HTTP-OPERATIONS.md with curl examples
- Update outlook-ops.md to document HTTP operations
- Support all 3 HTTP operations: searchMessages, getMessage, createMessage

### Out of Scope
_Explicitly list what this wave will NOT include to prevent scope creep._
- MCP server build/deployment (eliminated)
- .mcp.json configuration (eliminated)
- MSAL/WAM authentication (handled by Power Automate)
- Agent Identity authentication setup
- Additional skills beyond email-draft
- Integration with other connectors (OneDrive, SharePoint)
- Advanced email filtering or prioritization
- Email template customization
- Multiple mailbox support
- Production deployment and scaling

---

## 4. Tech Stack Validation

_Verify alignment with project's craft.json configuration._

| Component | Project Config | This Wave |
|-----------|---------------|-----------|
| Plugin Type | Plugin (Simple) | ✓ Matches - creating Claude Code plugin |
| Features | Shared utilities | ✓ Will use if needed |
| Skill Language | Markdown (SKILL.md) | ✓ Standard Claude Code skill format |
| HTTP Client | Bash tool with curl | ✓ Native to Claude Code |
| Platform Support | Cross-platform | ✓ Windows, macOS, Linux |

**⚠️ Mismatches**: None - plugin type and tech stack align with project configuration.

**Architecture Simplification**:
- **v1.0**: C# MCP server + .NET 8.0 + MSAL/WAM + Windows-only
- **v2.0**: HTTP POST via curl + cross-platform + no dependencies

---

## 5. Accessibility Requirements

_Default: WCAG 2.1 AA compliance. Adjust if project requires different._

**N/A** - This is a CLI plugin with no UI components. Accessibility requirements do not apply.

If future UI is added:
- [ ] Keyboard navigation for all interactive elements
- [ ] ARIA labels and roles where semantic HTML insufficient
- [ ] Focus management (visible focus, logical tab order)
- [ ] Color contrast ≥4.5:1 for normal text, ≥3:1 for large text
- [ ] Touch targets ≥44x44px for mobile
- [ ] Screen reader compatibility tested

**Lighthouse Accessibility Target**: N/A (no web interface)

---

## 6. Design Specifications

**N/A** - This is a CLI plugin with no visual design requirements.

**Plugin Structure Design** (Simplified):
```
Email Auto-Draft/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest (v2.0.0)
├── skills/
│   └── email-draft/             # Main skill
│       ├── SKILL.md            # HTTP-based workflow (2-stage)
│       └── outlook-ops.md      # HTTP operations reference
├── HTTP-OPERATIONS.md           # curl examples and testing
├── README.md                    # Simplified documentation
├── CONFIG-GUIDE.md              # Minimal config (mostly "no config needed")
├── craftworks/                  # (already exists)
└── workiqdatateam/              # (archived, not used)
```

**Removed Components** (vs v1.0):
- ❌ `.mcp.json` - No MCP server configuration
- ❌ `mcp-server/` directory - No executable to compile/deploy
- ❌ `MCP-TOOLS.md` - Replaced by HTTP-OPERATIONS.md

---

## 7. Testing Strategy

### Test Types Required
- [ ] Unit tests (N/A - using HTTP proxy)
- [x] Integration tests (HTTP proxy connectivity)
- [x] E2E tests (full email workflow)
- [ ] Accessibility tests (N/A - no UI)
- [x] Manual testing checklist

### Key Test Scenarios
| Scenario | Type | Priority |
|----------|------|----------|
| HTTP proxy connectivity test | Integration | P0 |
| searchMessages operation (list emails) | Integration | P0 |
| getMessage operation (get full content) | Integration | P0 |
| createMessage operation (create draft) | Integration | P0 |
| End-to-end /email-draft workflow | E2E | P0 |
| Draft appears in Outlook Drafts folder | E2E | P0 |
| Cross-platform compatibility (Win/Mac/Linux) | Integration | P1 |
| HTTP error handling (403, 404, 500) | Integration | P1 |

---

## 8. Technical Design

### Architecture Overview

**HTTP Proxy Integration**:
The plugin uses HTTP POST requests to a Power Automate proxy endpoint that routes to Microsoft Agent 365 Mail MCP server. All authentication is handled transparently by the Power Automate flow.

**Proxy Endpoint**:
```
https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI
```

**Three Core Operations**:

1. **searchMessages** - List/search emails:
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 10 unread emails from Inbox"}'
```

2. **getMessage** - Get full email content:
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "getMessage: Get full email content for message ID {messageId}"}'
```

3. **createMessage** - Create draft reply:
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "createMessage: Create draft reply to {email} with subject \"{subject}\" and body \"{body}\""}'
```

**Email-Draft Skill Workflow** (2-stage, simplified from v1.0's 3-stage):

**Stage 1: Retrieve Email** (No connection setup needed!)
- Use Bash tool with curl to call searchMessages
- Present list to user, get selection
- Use Bash tool with curl to call getMessage for selected email

**Stage 2: Generate & Save Draft**
- Analyze email content (sender, subject, body)
- Use Claude's generation to create reply text
- Use Bash tool with curl to call createMessage (saves draft, does NOT send)

### Key Components

**email-draft skill** (SKILL.md):
- Orchestrates 2-stage workflow (vs 3-stage in v1.0)
- Uses Bash tool for HTTP POST requests
- Embedded operation reference (outlook-ops.md) for quick lookup
- Error handling: HTTP 403/404/500

**outlook-ops.md** (HTTP Operations Reference):
- Documents 3 HTTP operations
- Provides curl examples for each
- Explains message parameter format
- Shows expected response structures

**HTTP-OPERATIONS.md** (Testing Guide):
- curl examples for all 3 operations
- Testing tips with jq for JSON parsing
- Error responses and troubleshooting
- Natural language message formatting

### Data Flow

```
User: /email-draft
  ↓
SKILL.md: Stage 1 (Retrieve Email)
  → Bash: curl POST searchMessages
  → User selects email from list
  → Bash: curl POST getMessage
  ↓
SKILL.md: Stage 2 (Generate & Save Draft)
  → Claude analyzes email content
  → Claude generates draft reply
  → Bash: curl POST createMessage
  ↓
User: Draft saved to Outlook Drafts folder ✓
```

### Dependencies

**External Dependencies**:
- curl (pre-installed on most systems)
- jq (optional, for JSON parsing)
- Microsoft 365 account with Outlook access
- Power Automate proxy URL (with signature)

**Internal Dependencies**:
- craftworks/ (plugin framework - already cloned)
- Claude Code CLI (for skill execution)
- Bash tool (native to Claude Code)

**Removed Dependencies** (vs v1.0):
- ❌ .NET 8.0 Runtime
- ❌ Windows 10/11 (now cross-platform)
- ❌ Azure AD tenant ID
- ❌ Power Platform environment ID

### Build Requirements

**No Build Needed!** (vs v1.0's MCP server build)

Simply create skill files:
1. `skills/email-draft/SKILL.md` - Main orchestration
2. `skills/email-draft/outlook-ops.md` - HTTP operations reference
3. `.claude-plugin/plugin.json` - Plugin manifest (v2.0.0)
4. `HTTP-OPERATIONS.md` - curl examples
5. `README.md` - Simplified documentation
6. `CONFIG-GUIDE.md` - Minimal config guide

---

## 9. Implementation Pulses

| # | Pulse | Stage | Role | Description |
|---|-------|-------|------|-------------|
| 2 | test-proxy | execution | backend | Test HTTP proxy connectivity with all 3 operations (searchMessages, getMessage, createMessage) |
| 3 | create-email-skill | execution | plugin-commands | Create skills/email-draft/SKILL.md with 2-stage HTTP workflow, update outlook-ops.md with HTTP operations |
| 4 | create-http-docs | execution | technical-writer | Create HTTP-OPERATIONS.md with curl examples, update CONFIG-GUIDE.md with simplified setup |
| 5 | update-manifest | execution | backend | Update .claude-plugin/plugin.json to v2.0.0, add platform support, remove mcpServers reference |
| 6 | test-integration | validation | testing | Test full workflow: HTTP connectivity → email retrieval → draft generation → save to Drafts |
| 7 | write-documentation | documentation | technical-writer | Update README.md with HTTP proxy approach, simplify setup instructions, add comparison table |

---

## 10. Risk Mitigation

### Risk 1: Proxy URL Signature Expiry
**Impact**: HTTP 403 Forbidden errors
**Likelihood**: Low (signatures last months/years)
**Mitigation**:
- Document how to regenerate proxy URL in Power Automate
- Provide clear error message with fix instructions
- URL signatures typically last months/years
- Add troubleshooting section for 403 errors

### Risk 2: Power Automate Flow Unavailable
**Impact**: HTTP timeouts or 500 errors
**Likelihood**: Low (Power Automate is highly available)
**Mitigation**:
- Document how to check flow status in Power Automate
- Provide fallback instructions for recreating flow
- Monitor flow run history for errors
- Set reasonable timeout in curl commands (30s)

### Risk 3: Email ID Not Found
**Impact**: HTTP 404 errors on getMessage
**Likelihood**: Medium (stale email IDs)
**Mitigation**:
- Validate email ID from searchMessages before calling getMessage
- Handle 404 gracefully with user-friendly message
- Suggest refreshing email list if stale
- Document error handling in skill

### Risk 4: Network Connectivity Issues
**Impact**: Connection timeouts
**Likelihood**: Low (standard HTTP)
**Mitigation**:
- Set reasonable timeout in curl commands (30s)
- Retry logic for transient failures
- Clear error messages distinguishing network vs API errors
- Works on any network (not Windows-specific)

### Risk 5: Draft Creation Confusion
**Impact**: User thinks draft was sent
**Likelihood**: Medium (user expectation)
**Mitigation**:
- **Clear messaging**: "Draft saved to Drafts folder (not sent)"
- **Verification step**: Prompt user to check Outlook Drafts
- **Documentation**: Emphasize createMessage = draft, not send
- Add visual confirmation in skill output

---

## 11. Security Considerations

**Authentication & Authorization**:
- All authentication handled by Power Automate flow
- User-delegated credentials (no Service Principal issues)
- No OAuth tokens exposed to client
- No client-side token caching needed
- Proxy URL signature provides access control

**Secrets Management**:
- Proxy URL with signature is the only credential
- Can be updated if compromised (regenerate in Power Automate)
- No tenant IDs, environment IDs, or app secrets needed
- Connection details never exposed to skill

**Data Privacy**:
- Email content processed locally by Claude Code
- No email data sent to external servers (except Microsoft's own APIs)
- Generated replies reviewed by user before sending
- No email content logged or cached by plugin
- Proxy routes to Microsoft's own infrastructure

---

## 12. Rollback Plan

If HTTP proxy implementation fails or causes issues:

1. **Rollback Skill**: Remove `skills/email-draft/` directory
2. **Rollback Plugin**: Run `claude plugin uninstall email-auto-draft`
3. **Rollback HTTP Docs**: Remove `HTTP-OPERATIONS.md`
4. **Restore v1.0 (if needed)**: Checkout MCP-based implementation from git
5. **Document Issues**: Record failure reasons for future attempts

**Rollback Time**: <5 minutes (vs 30+ minutes with MCP server cleanup)

---

## Notes

**Key Files to Create** (Simplified):
1. `.claude-plugin/plugin.json` - Plugin manifest v2.0.0
2. `skills/email-draft/SKILL.md` - HTTP-based workflow (2-stage)
3. `skills/email-draft/outlook-ops.md` - HTTP operations reference
4. `HTTP-OPERATIONS.md` - curl examples and testing guide
5. `README.md` - Simplified setup documentation
6. `CONFIG-GUIDE.md` - Minimal config (mostly "no config needed")

**Pre-existing Files** (do not modify):
- `craftworks/` - Plugin framework (reference only)
- `workiqdatateam/` - MCP server source (archived, not used in v2.0)
- `email-autodraft-plan.md` - Implementation plan v2.0 (HTTP proxy)

**Configuration Values** (Simplified):
- Proxy URL (hardcoded in skill)
- No tenant IDs, environment IDs, or app secrets needed

**Testing with Real Data**:
- Requires real Microsoft 365 mailbox for E2E testing
- Test with unread emails in Inbox folder
- Verify draft generation matches email context
- **CRITICAL**: Confirm drafts appear in Drafts folder (NOT Sent Items)

**Comparison vs v1.0 (MCP)**:

| Aspect | v1.0 (MCP) | v2.0 (HTTP Proxy) |
|--------|------------|-------------------|
| **Authentication** | MSAL/WAM + Agent Identity | Handled by Power Automate |
| **Configuration** | Tenant ID, Environment ID, App IDs | None (proxy URL hardcoded) |
| **Platform Support** | Windows only | Windows, macOS, Linux |
| **Dependencies** | .NET 8.0, C# executable | curl (pre-installed) |
| **Build Process** | dotnet build, copy exe | No build needed |
| **Troubleshooting** | MCP protocol, token cache, 403 errors | Standard HTTP errors |
| **Performance** | 50s+ (MCP overhead) | <20s (direct HTTP) |
| **Setup Time** | 30-60 minutes | <5 minutes |
