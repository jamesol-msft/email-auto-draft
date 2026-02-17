# email-draft

Generate draft email replies using Power Automate HTTP proxy with 2-stage workflow.

**⚠️ CRITICAL**: This skill **SAVES DRAFTS ONLY** - it does NOT automatically send emails. Users must manually review and send drafts from their Outlook client.

---

## Architecture

```
Claude Code CLI
  └─→ Email-Draft Skill (Bash + curl)
      └─→ Power Automate HTTP Proxy (async)
          └─→ Microsoft Agent 365 Mail MCP Server
              └─→ Microsoft Graph API
                  └─→ Outlook Mailbox
```

**Key Change from v1.0**: No MCP server, no client-side authentication. Power Automate flow handles all authentication and returns async responses (HTTP 202).

---

## Usage

```bash
/email-draft
```

The skill guides you through a 2-stage workflow to create an email draft:

1. **Retrieve Email** - Select email from your unread messages
2. **Generate & Save Draft** - AI-generated reply saved to Drafts folder

**No connection setup needed** - authentication handled by Power Automate.

---

## HTTP Proxy Configuration

**Proxy URL** (hardcoded):
```bash
PROXY_URL="https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI"
```

**Response Pattern**: Async (HTTP 202 Accepted)
- Initial POST returns flow execution metadata
- Poll `outputsLink` to retrieve actual results
- Default timeout: 30 seconds
- Polling interval: 2 seconds

---

## Stage 1: Retrieve Email

### Objective
List unread emails and retrieve full content of selected email for context.

### Steps

#### 1.1 List Unread Emails

**Request**:
```bash
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 10 unread emails from Inbox"}')
```

**Response** (HTTP 202):
```json
{
  "properties": {
    "status": "Running",
    "trigger": {
      "outputsLink": {
        "uri": "https://[...]/contents/TriggerOutputs?[...]"
      }
    }
  }
}
```

**Poll for Results**:
```bash
# Extract outputsLink
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

# Poll with timeout (30s max, 2s interval)
max_attempts=15
attempt=0
while [ $attempt -lt $max_attempts ]; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
    # Got results
    break
  fi

  sleep 2
  attempt=$((attempt + 1))
done

# Check if timeout
if [ $attempt -eq $max_attempts ]; then
  echo "❌ Timeout waiting for email list"
  exit 1
fi
```

**Parse Email List**:
```bash
# Extract emails from result
emails=$(echo "$result" | jq -r '.body.value // .value // []')
```

**Display Format**:
```
📧 Your unread emails:

1. From: john.doe@example.com
   Subject: Project Update - Q1 Deliverables
   Received: 2 hours ago

2. From: jane.smith@example.com
   Subject: Meeting Reschedule Request
   Received: 5 hours ago

3. From: team@company.com
   Subject: [Action Required] Security Policy Update
   Received: 1 day ago

Select email number (1-10) or 'c' to cancel:
```

**User Input**:
Use `AskUserQuestion` tool to get email selection:
```javascript
await AskUserQuestion({
  questions: [{
    question: "Which email would you like to reply to?",
    header: "Email",
    options: [
      { label: "Email 1", description: "[subject from email 1]" },
      { label: "Email 2", description: "[subject from email 2]" },
      // ... up to 4 options per question limit
    ],
    multiSelect: false
  }]
})
```

---

#### 1.2 Get Full Email Content

**Request**:
```bash
message_id="[extracted from selected email]"
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"getMessage: Get full email content for message ID $message_id\"}")
```

**Poll for Results** (same pattern as 1.1):
```bash
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

# Poll with 30s timeout
max_attempts=15
attempt=0
while [ $attempt -lt $max_attempts ]; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
    break
  fi

  sleep 2
  attempt=$((attempt + 1))
done
```

**Parse Email Content**:
```bash
email_from=$(echo "$result" | jq -r '.body.from.emailAddress.address')
email_subject=$(echo "$result" | jq -r '.body.subject')
email_body=$(echo "$result" | jq -r '.body.body.content')
email_date=$(echo "$result" | jq -r '.body.receivedDateTime')
```

**Progress Indicator**:
```
⏳ Retrieving email details...
   [⣾] Polling for results... (attempt 3/15)
```

---

## Stage 2: Generate & Save Draft

### Objective
Generate contextually appropriate reply using AI, preview for user approval, save to Outlook Drafts folder.

### Steps

#### 2.1 Analyze Email Context

Extract key information for reply generation:
- **Sender**: `$email_from`
- **Subject**: `$email_subject`
- **Body**: `$email_body` (first 500 chars for context)
- **Date**: `$email_date`

#### 2.2 Generate Draft Reply (Claude AI)

Use inline prompt to generate draft:
```
You are drafting a professional email reply.

ORIGINAL EMAIL:
From: {email_from}
Subject: {email_subject}
Body:
{email_body}

CONTEXT:
- Received: {email_date}

TASK:
Generate a professional, contextually appropriate reply that:
1. Addresses the sender's main points
2. Maintains appropriate tone (professional but friendly)
3. Provides clear, actionable response
4. Keeps length proportional to original email
5. Uses proper email etiquette (greeting, closing)

Return ONLY the reply body text, no subject line.
```

**Store Generated Reply**:
```bash
draft_body="[AI-generated reply text]"
```

---

#### 2.3 Preview Draft for User Approval

**Display Format**:
```
╔══════════════════════════════════════════════════════════════╗
║ DRAFT REPLY PREVIEW                                          ║
╠══════════════════════════════════════════════════════════════╣
║ To: john.doe@example.com                                     ║
║ Subject: RE: Project Update - Q1 Deliverables               ║
╠══════════════════════════════════════════════════════════════╣

Hi John,

Thank you for the comprehensive Q1 update. The deliverables look
great and align well with our strategic objectives.

I have a few clarifying questions on the timeline for Phase 2:
1. What's the expected completion date for the API integration?
2. Do we need additional resources for the testing phase?

Let's schedule a brief sync this week to discuss these details.

Best regards,
[Your Name]

╠══════════════════════════════════════════════════════════════╣
║ ⚠️  IMPORTANT: This draft will be SAVED to your Drafts      ║
║    folder. It will NOT be sent automatically.                ║
║    Review and send manually from Outlook.                    ║
╚══════════════════════════════════════════════════════════════╝

Actions:
  [s] Save draft to Outlook
  [e] Edit draft (manual input)
  [r] Regenerate with different tone
  [c] Cancel

Your choice:
```

**User Action** (using AskUserQuestion):
```javascript
await AskUserQuestion({
  questions: [{
    question: "What would you like to do with this draft?",
    header: "Action",
    options: [
      { label: "Save draft", description: "Save to Outlook Drafts folder" },
      { label: "Regenerate", description: "Generate a different version" },
      { label: "Cancel", description: "Discard and exit" }
    ],
    multiSelect: false
  }]
})
```

---

#### 2.4 Save Draft to Outlook

**Request**:
```bash
# Escape quotes in body for JSON
draft_body_escaped=$(echo "$draft_body" | jq -Rs .)
subject_escaped=$(echo "RE: $email_subject" | jq -Rs .)
to_escaped=$(echo "$email_from" | jq -Rs .)

response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"createMessage: Create draft reply to $to_escaped with subject $subject_escaped and body $draft_body_escaped\"}")
```

**Poll for Results** (same pattern):
```bash
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

max_attempts=15
attempt=0
while [ $attempt -lt $max_attempts ]; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
    break
  fi

  sleep 2
  attempt=$((attempt + 1))
done

# Check if timeout
if [ $attempt -eq $max_attempts ]; then
  echo "❌ Timeout saving draft"
  exit 1
fi
```

**Parse Draft ID**:
```bash
draft_id=$(echo "$result" | jq -r '.body.id // .id')
```

**Success Display**:
```
✅ Draft saved successfully!

📁 Location: Outlook → Drafts folder
📧 Subject: RE: Project Update - Q1 Deliverables
🆔 Draft ID: {draft_id}

⚠️  NEXT STEPS:
1. Open Outlook (desktop or web)
2. Go to Drafts folder
3. Review the draft email
4. Make any final edits
5. Click Send when ready

The draft will NOT be sent automatically.
You have full control over when to send.
```

**Progress Indicator**:
```
⏳ Saving draft to Outlook...
   [⣾] Polling for confirmation... (attempt 5/15)
```

---

## Error Handling

### HTTP Errors

**Error**: `HTTP 403 Forbidden`
```
❌ Proxy signature expired.

FIX: Regenerate proxy URL from Power Automate flow
     1. Open Power Automate flow editor
     2. Copy new manual trigger URL
     3. Update PROXY_URL in this SKILL.md
```

**Error**: `HTTP 404 Not Found`
```
❌ Email not found (may have been deleted).

FIX: Return to email list and select another email
```

**Error**: `HTTP 500 Server Error`
```
❌ Power Automate flow error.

FIX: Check flow run history in Power Automate portal
     - Look for failed runs
     - Check error messages
     - Verify MCP server connection
```

### Timeout Errors

**Error**: `Timeout waiting for results (30s)`
```
❌ Operation timed out.

POSSIBLE CAUSES:
• Slow network connection
• Power Automate flow taking too long
• MCP server not responding

FIX:
1. Retry the operation
2. Check Power Automate flow run history
3. Verify network connectivity
```

### Polling Failures

**Error**: `outputsLink not found in response`
```
❌ Cannot retrieve results - invalid response format.

FIX: Verify Power Automate flow is configured correctly
     Expected response format:
     {
       "properties": {
         "trigger": {
           "outputsLink": { "uri": "..." }
         }
       }
     }
```

---

## Helper Functions

### poll_for_results()

**Usage**:
```bash
poll_for_results() {
  local outputs_url="$1"
  local max_attempts=15
  local attempt=0

  while [ $attempt -lt $max_attempts ]; do
    local result=$(curl -s "$outputs_url")
    local status=$(echo "$result" | jq -r '.status // "unknown"')

    if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
      echo "$result"
      return 0
    fi

    echo "   [⣾] Polling... (attempt $((attempt + 1))/$max_attempts)" >&2
    sleep 2
    attempt=$((attempt + 1))
  done

  echo "Timeout" >&2
  return 1
}
```

**Example**:
```bash
response=$(curl -s -X POST "$PROXY_URL" -H "Content-Type: application/json" -d "$payload")
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
result=$(poll_for_results "$outputs_url") || {
  echo "❌ Timeout waiting for results"
  exit 1
}
```

---

## Configuration

### Proxy URL Update

If proxy signature expires (HTTP 403), regenerate URL:

1. Open Power Automate (https://make.powerautomate.com)
2. Navigate to flow: "Microsoft Agent 365 Mail Proxy"
3. Edit flow
4. Click on "manual" trigger
5. Copy the "HTTP POST URL"
6. Update `PROXY_URL` variable at top of this SKILL.md

**Signature Validity**: Proxy signatures typically valid for 6-12 months

---

## Performance

### Expected Response Times

| Operation | Initial POST | Polling Duration | Total Time |
|-----------|--------------|------------------|------------|
| searchMessages | 0.5-1s | 2-6s | 2.5-7s |
| getMessage | 0.5-1s | 2-6s | 2.5-7s |
| createMessage | 0.5-1s | 2-6s | 2.5-7s |

**Total Workflow**: 8-25 seconds (vs 50s+ with MCP v1.0)

**Performance Notes**:
- Async pattern adds 2-6s polling overhead per operation
- Still 60% faster than MCP-based approach
- Polling interval: 2s (configurable)
- Max timeout: 30s per operation

---

## Limitations

### Current Version (2.0.0)
- **Async only**: Flow returns 202, requires polling (no sync option)
- **Outlook only**: Requires Office 365 Outlook (not Gmail, other providers)
- **Unread emails only**: Shows top 10 unread messages from Inbox
- **Simple replies**: No support for Reply All, Forward, or attachments
- **Single recipient**: Replies to original sender only (no CC/BCC)
- **Polling overhead**: 2-6s delay per operation for async polling

### Future Enhancements
- Support for synchronous response mode (if flow reconfigured)
- Reply All with CC preservation
- Attachment handling
- Custom reply templates
- Multi-provider support (Gmail, Exchange)
- Configurable polling intervals and timeouts

---

## Technical Details

See [outlook-ops.md](./outlook-ops.md) for detailed HTTP operation documentation.

See [test-proxy-results.md](../../context/craft/email-auto-draft/01+power-platform-mcp-setup/pulses/02+test-proxy-results.md) for proxy connectivity test results.

---

## Comparison: v1.0 vs v2.0

| Aspect | v1.0 (MCP) | v2.0 (HTTP Proxy) |
|--------|------------|-------------------|
| **Authentication** | MSAL/WAM + Agent Identity | Power Automate (user-delegated) |
| **Configuration** | Tenant ID, Environment ID, App IDs | Proxy URL only |
| **Platform Support** | Windows only | Windows, macOS, Linux |
| **Dependencies** | .NET 8.0, C# executable | curl, jq (pre-installed) |
| **Build Process** | dotnet build, copy exe | No build needed |
| **Response Mode** | Synchronous | Asynchronous (202 + polling) |
| **Performance** | 50s+ total workflow | 8-25s total workflow |
| **Setup Time** | 30-60 minutes | <5 minutes |
| **Troubleshooting** | MCP protocol, token cache, 403 errors | HTTP errors, polling timeouts |

---

## Support

For issues or questions:
- **HTTP Proxy**: See test-proxy-results.md for troubleshooting
- **Power Automate Flow**: Check flow run history for errors
- **Async Pattern**: See HTTP-OPERATIONS.md for polling examples
