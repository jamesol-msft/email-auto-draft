# Configuration Guide

## ✅ Quick Start: No Configuration Required!

The email-draft plugin uses an **HTTP proxy approach** - all authentication and configuration is handled by the Power Automate flow. You don't need to configure anything to start using the plugin.

```bash
# Install plugin
cd "C:\Users\jamesol\ClaudeCodePOCs\Email Auto-Draft"
claude plugin install .

# Use immediately
claude
> /email-draft
```

**That's it!** No tenant IDs, no environment IDs, no OAuth setup, no MCP server to build.

---

## What Changed from v1.0?

### v1.0 (MCP Approach) - Complex Setup ❌

**Required Configuration**:
- Azure AD Tenant ID
- Power Platform Environment ID
- MCP server executable (C# build)
- .mcp.json configuration file
- Interactive OAuth flow on first run
- Windows-only (MSAL/WAM dependency)

**Setup Time**: 30-60 minutes

### v2.0 (HTTP Proxy) - Zero Config ✅

**Required Configuration**: None

**Setup Time**: < 1 minute

**How It Works**:
```
Your Computer              Cloud
     ↓                       ↓
Email-Draft Skill  →  Power Automate Flow
                      (handles all auth)
                            ↓
                      MS Graph API
                            ↓
                      Your Outlook
```

Authentication happens in the Power Automate flow using **user-delegated credentials** - no client-side setup needed.

---

## Optional: Update Proxy URL

The proxy URL is hardcoded in the skill and typically valid for **6-12 months**. If you see HTTP 403 errors, the signature may have expired.

### When to Update

**Symptoms**:
- HTTP 403 Forbidden errors
- "Signature is invalid or expired" message

### How to Update

1. **Open Power Automate**
   - Go to: https://make.powerautomate.com
   - Sign in with your Microsoft 365 account

2. **Find the Flow**
   - Navigate to: "My flows"
   - Look for: "Microsoft Agent 365 Mail Proxy"
   - Click to open flow

3. **Get New URL**
   - Click "Edit" at the top
   - Click on the "manual" trigger (first step)
   - Copy the "HTTP POST URL" field

4. **Update Skill**
   - Open: `skills/email-draft/SKILL.md`
   - Find line ~42: `PROXY_URL="https://..."`
   - Replace with new URL
   - Save file

5. **Test**
   ```bash
   curl -X POST "NEW_PROXY_URL" \
     -H "Content-Type: application/json" \
     -d '{"message": "searchMessages: Get top 1 unread email from Inbox"}' \
     -w "\nHTTP Status: %{http_code}\n"
   ```

   **Expected**: HTTP 202 (not 403)

---

## Troubleshooting

### HTTP 403 Forbidden

**Cause**: Proxy signature expired

**Fix**: Follow "Update Proxy URL" steps above

**Prevention**: Update URL every 6 months proactively

---

### HTTP 404 Not Found

**Cause**: Email ID not found (email may have been deleted or moved)

**Fix**: Run fresh `searchMessages` to get current email IDs

**Example**:
```bash
# Don't reuse old message IDs
# Always search first, then get message
/email-draft
```

---

### HTTP 500 Server Error

**Cause**: Power Automate flow error or Microsoft Graph API issue

**Fix**:
1. Check Power Automate flow run history:
   - https://make.powerautomate.com
   - "My flows" → "Microsoft Agent 365 Mail Proxy"
   - Click "Run history"
   - Find recent failed run
   - View error details

2. Common issues:
   - MCP server not responding
   - Microsoft Graph API throttling
   - Connection timeout

---

### Timeout (30s)

**Cause**: Slow network, flow taking too long, or MCP server delay

**Fix**:
1. Check network speed:
   ```bash
   curl -w "Time: %{time_total}s\n" https://example.com
   ```

2. Check Power Automate flow run history (may show slow step)

3. Retry the operation - may be temporary slowness

4. If persistent, contact Power Platform admin

---

### Connection Timeout

**Cause**: Network connectivity issue or proxy unavailable

**Fix**:
1. Test network:
   ```bash
   ping powerplatform.com
   ```

2. Test proxy connectivity:
   ```bash
   curl -X POST "$PROXY_URL" \
     -H "Content-Type: application/json" \
     -d '{"message": "searchMessages: Get top 1 unread email"}' \
     --max-time 10
   ```

3. Check firewall/proxy settings (corporate network may block)

---

## Platform Support

### Supported Platforms

- ✅ **Windows** (10, 11)
- ✅ **macOS** (10.15+)
- ✅ **Linux** (Ubuntu, Debian, RHEL, etc.)

### Requirements

**All Platforms**:
- `curl` (pre-installed on most systems)
- `jq` (optional, for JSON parsing)

**Install jq** (optional but recommended):
```bash
# Windows
choco install jq

# macOS
brew install jq

# Linux (Debian/Ubuntu)
apt-get install jq

# Linux (RHEL/CentOS)
yum install jq
```

---

## Performance

### Expected Response Times

| Operation | Time | Notes |
|-----------|------|-------|
| Initial HTTP POST | 0.5-1s | Fast, authenticated by Power Automate |
| Polling (15 attempts) | 2-6s | Depends on flow execution time |
| **Total per operation** | **2.5-7s** | Much faster than v1.0 (50s+) |

**Full Workflow** (list emails + read + create draft):
- **Best case**: 8 seconds
- **Typical**: 15 seconds
- **Worst case**: 25 seconds (with slow polling)

**Comparison to v1.0**:
- v1.0 (MCP): 50-60 seconds typical
- v2.0 (HTTP Proxy): 15 seconds typical
- **60% faster** ⚡

---

## Security & Privacy

### How Authentication Works

1. **Power Automate Flow**: Runs in Microsoft cloud with your user identity
2. **User-Delegated Credentials**: Flow accesses your Outlook using your permissions
3. **No Client Secrets**: No credentials stored on your computer
4. **Proxy URL**: Contains signature (like a temporary password) valid for 6-12 months

### What Has Access?

- **Power Automate Flow**: Can read/write emails in your Outlook (with your permissions)
- **MCP Server** (in cloud): Called by flow, accesses Microsoft Graph API
- **Your Computer**: Only sends HTTP requests, no auth tokens stored

### Data Privacy

- **Email content**: Sent to Claude AI for draft generation (standard Claude privacy policy applies)
- **Proxy URL**: Contains signature but no credentials, safe to store in skill file
- **No logs**: Plugin doesn't log email content or personal data

---

## Comparison: v1.0 vs v2.0

| Aspect | v1.0 (MCP) | v2.0 (HTTP Proxy) |
|--------|------------|-------------------|
| **Configuration** | Tenant ID, Environment ID, .mcp.json | None |
| **Authentication** | Interactive OAuth on first run | Handled by Power Automate |
| **Build Process** | `dotnet build` MCP server | No build |
| **Platform** | Windows only | Windows, macOS, Linux |
| **Dependencies** | .NET 8.0, C# exe | curl (pre-installed) |
| **Setup Time** | 30-60 minutes | < 1 minute |
| **Troubleshooting** | Token cache, MSAL errors, 403s | HTTP errors only |
| **Performance** | 50-60s per workflow | 15s per workflow |

---

## Advanced: Customize Polling

If you want to adjust polling behavior (advanced users only):

### Edit SKILL.md

File: `skills/email-draft/SKILL.md`

**Line ~90**: Adjust polling attempts
```bash
# Default: 15 attempts (30s timeout)
max_attempts=15

# For slow networks (60s timeout)
max_attempts=30

# For fast networks (20s timeout)
max_attempts=10
```

**Line ~102**: Adjust polling interval
```bash
# Default: 2 seconds
sleep 2

# Faster (1 second, more network traffic)
sleep 1

# Slower (3 seconds, less network traffic)
sleep 3
```

---

## Getting Help

### Check Status

```bash
# Test proxy connectivity
curl -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 1 unread email from Inbox"}' \
  -w "\nHTTP Status: %{http_code}\n"
```

**Expected**: HTTP 202 Accepted

### Common Issues Checklist

- [ ] HTTP 403 → Regenerate proxy URL
- [ ] HTTP 404 → Use current email ID from recent search
- [ ] HTTP 500 → Check Power Automate flow run history
- [ ] Timeout → Check network speed, increase polling attempts
- [ ] Connection error → Check firewall/proxy settings

### Documentation

- **HTTP Operations**: See [HTTP-OPERATIONS.md](./HTTP-OPERATIONS.md)
- **Skill Reference**: See [skills/email-draft/SKILL.md](./skills/email-draft/SKILL.md)
- **API Details**: See [skills/email-draft/outlook-ops.md](./skills/email-draft/outlook-ops.md)
- **Test Results**: See [test-proxy-results.md](./context/craft/email-auto-draft/01+power-platform-mcp-setup/pulses/02+test-proxy-results.md)

### Support Resources

- **Power Automate Help**: https://learn.microsoft.com/en-us/power-automate/
- **Microsoft Graph API**: https://learn.microsoft.com/en-us/graph/
- **Claude Code Docs**: https://claude.com/claude-code

---

## Migration from v1.0

If you're upgrading from the MCP-based v1.0:

### What to Remove

1. **Delete MCP server files**:
   ```bash
   rm -rf mcp-server/
   ```

2. **Delete .mcp.json**:
   ```bash
   rm .mcp.json
   ```

3. **Clear token cache** (optional cleanup):
   ```bash
   # Windows
   rmdir /s "%LOCALAPPDATA%\PowerPlatformConnectorSkill"
   ```

### What to Keep

- Plugin manifest: `.claude-plugin/plugin.json` (will be updated to v2.0.0)
- Skill files: `skills/email-draft/` (will be rewritten for HTTP)

### Update Process

1. Pull latest code (contains HTTP proxy updates)
2. Remove old MCP files (see above)
3. Test HTTP proxy: `curl -X POST "$PROXY_URL" ...`
4. Run skill: `/email-draft`

**No reconfiguration needed** - HTTP proxy works immediately.

---

## FAQs

**Q: Do I need Azure AD permissions?**
A: No, authentication is handled by Power Automate flow.

**Q: Do I need to register an app in Azure?**
A: No, not for the client. Power Automate flow handles this.

**Q: Can I use this without a Microsoft 365 license?**
A: No, you need access to a Microsoft 365 mailbox (Outlook).

**Q: Does this work with Gmail?**
A: No, currently Outlook/Office 365 only.

**Q: How do I know if the proxy URL expired?**
A: You'll see HTTP 403 Forbidden errors.

**Q: Is my email data secure?**
A: Yes, it's sent via HTTPS and follows standard Microsoft security practices. Draft generation uses Claude AI (standard Claude privacy policy).

**Q: Will this automatically send emails?**
A: No, drafts are saved to your Drafts folder for manual review and sending.

**Q: Can I customize the proxy URL?**
A: Yes, see "Optional: Update Proxy URL" section above.
