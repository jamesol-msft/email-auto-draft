# Microsoft Agent 365 Mail Operations via HTTP Proxy

This document describes the HTTP operations available through the Power Automate HTTP proxy for accessing Microsoft 365 Outlook email functionality.

---

## Architecture

```
HTTP Client (curl)
  ↓
Power Automate HTTP Proxy (async)
  ↓
Microsoft Agent 365 Mail MCP Server
  ↓
Microsoft Graph API
  ↓
Outlook Mailbox
```

**Response Pattern**: Asynchronous (HTTP 202 Accepted)
- Initial POST returns flow execution metadata
- Client must poll `outputsLink` to retrieve actual results
- Polling interval: 2 seconds (recommended)
- Max timeout: 30 seconds per operation

---

## Proxy Endpoint

**Base URL**:
```
https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI
```

**Authentication**: Handled by Power Automate flow (user-delegated credentials)

**Request Format**:
- **Method**: POST
- **Content-Type**: application/json
- **Body**: `{"message": "<operation description>"}`

**Response Format** (HTTP 202):
```json
{
  "properties": {
    "status": "Running",
    "workflow": { ... },
    "trigger": {
      "outputsLink": {
        "uri": "https://[...]/TriggerOutputs?[...]"
      }
    }
  }
}
```

---

## Operations

### 1. searchMessages

**Purpose**: List/search emails from mailbox

**Request Message Format**:
```
searchMessages: Get top {count} unread emails from {folder}
```

**Examples**:
```bash
# Get top 10 unread emails from Inbox
curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 10 unread emails from Inbox"}'

# Get top 5 unread emails
curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 5 unread emails from Inbox"}'
```

**Initial Response** (HTTP 202):
```json
{
  "properties": {
    "status": "Running",
    "trigger": {
      "outputsLink": {
        "uri": "https://[...]/TriggerOutputs?[...]",
        "contentVersion": "...",
        "contentSize": 2515
      }
    }
  },
  "id": "/workflows/.../runs/[runId]"
}
```

**Polling for Results**:
```bash
# Extract outputsLink
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

# Poll for results (max 15 attempts, 2s interval)
for i in {1..15}; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
    echo "$result"
    break
  fi

  sleep 2
done
```

**Final Result Format**:
```json
{
  "body": {
    "value": [
      {
        "id": "AAMkAGU3MjYyZmYxLWNiYzItNDg4Yy1hNjgzLWRlOWU5MWY0ZWU3MABGAAAAAADvKWMhaIrNRZPkuKQRTL1PBwCZK_-PM-GKTYuaI-ovAS5aAAAAAAEMAACZK_-PM-GKTYuaI-ovAS5aAABiov3CAAA=",
        "subject": "Project Update - Q1 Deliverables",
        "from": {
          "emailAddress": {
            "name": "John Doe",
            "address": "john.doe@example.com"
          }
        },
        "receivedDateTime": "2026-02-16T14:30:00Z",
        "isRead": false,
        "hasAttachments": false
      }
    ]
  }
}
```

**Key Fields**:
- `body.value`: Array of email objects
- `id`: Message ID (use for getMessage)
- `subject`: Email subject line
- `from.emailAddress.address`: Sender email
- `receivedDateTime`: ISO 8601 timestamp
- `isRead`: Boolean flag
- `hasAttachments`: Boolean flag

---

### 2. getMessage

**Purpose**: Retrieve full email content including body

**Request Message Format**:
```
getMessage: Get full email content for message ID {messageId}
```

**Example**:
```bash
message_id="AAMkAGU3MjYyZmYxLWNiYzItNDg4Yy1hNjgzLWRlOWU5MWY0ZWU3MABGAAAAAADvKWMhaIrNRZPkuKQRTL1PBwCZK_-PM-GKTYuaI-ovAS5aAAAAAAEMAACZK_-PM-GKTYuaI-ovAS5aAABiov3CAAA="

curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"getMessage: Get full email content for message ID $message_id\"}"
```

**Initial Response** (HTTP 202): Same as searchMessages

**Polling**: Same polling pattern as searchMessages

**Final Result Format**:
```json
{
  "body": {
    "id": "AAMkAGU3...",
    "subject": "Project Update - Q1 Deliverables",
    "from": {
      "emailAddress": {
        "name": "John Doe",
        "address": "john.doe@example.com"
      }
    },
    "toRecipients": [
      {
        "emailAddress": {
          "name": "Your Name",
          "address": "you@example.com"
        }
      }
    ],
    "ccRecipients": [],
    "receivedDateTime": "2026-02-16T14:30:00Z",
    "body": {
      "contentType": "HTML",
      "content": "<html><body><p>Email body content here...</p></body></html>"
    },
    "importance": "normal",
    "isRead": false,
    "hasAttachments": false,
    "conversationId": "AAQkAGU3..."
  }
}
```

**Key Fields**:
- `body`: Email object
- `body.body.content`: Email body (HTML or plain text)
- `body.body.contentType`: "HTML" or "Text"
- `from.emailAddress.address`: Sender email
- `toRecipients`: Array of recipients
- `ccRecipients`: Array of CC recipients
- `importance`: "low" | "normal" | "high"

**Parsing HTML Body**:
```bash
# Extract plain text from HTML (basic)
email_body=$(echo "$result" | jq -r '.body.body.content' | sed 's/<[^>]*>//g')

# Or use html2text if available
email_body=$(echo "$result" | jq -r '.body.body.content' | html2text)
```

---

### 3. createMessage

**Purpose**: Create draft reply in Outlook Drafts folder

**Request Message Format**:
```
createMessage: Create draft reply to {recipient} with subject "{subject}" and body "{body}"
```

**Example**:
```bash
recipient="john.doe@example.com"
subject="RE: Project Update - Q1 Deliverables"
body="Hi John,\n\nThank you for the update. The deliverables look great.\n\nBest regards"

# Escape for JSON
body_escaped=$(echo "$body" | jq -Rs .)
subject_escaped=$(echo "$subject" | jq -Rs .)

curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"createMessage: Create draft reply to $recipient with subject $subject_escaped and body $body_escaped\"}"
```

**Initial Response** (HTTP 202): Same as searchMessages

**Polling**: Same polling pattern as searchMessages

**Final Result Format**:
```json
{
  "body": {
    "id": "AAQkAGU3MjYyZmYxLWNiYzItNDg4Yy1hNjgzLWRlOWU5MWY0ZWU3MABGAAAAAAA...",
    "subject": "RE: Project Update - Q1 Deliverables",
    "toRecipients": [
      {
        "emailAddress": {
          "address": "john.doe@example.com"
        }
      }
    ],
    "body": {
      "contentType": "Text",
      "content": "Hi John,\n\nThank you for the update..."
    },
    "isDraft": true
  }
}
```

**Key Fields**:
- `body.id`: Draft message ID
- `body.isDraft`: Should be `true`
- `body.subject`: Draft subject
- `body.toRecipients`: Draft recipients

**Important**:
- Draft is saved to Outlook Drafts folder
- Draft is **NOT sent** automatically
- User must manually review and send from Outlook

---

## Error Handling

### HTTP Status Codes

**200 OK**: Not used in current async configuration

**202 Accepted**: Flow execution started, poll for results
```json
{
  "properties": {
    "status": "Running",
    "trigger": {
      "outputsLink": { "uri": "..." }
    }
  }
}
```

**403 Forbidden**: Proxy signature expired
```json
{
  "error": {
    "code": "Forbidden",
    "message": "The signature is invalid or expired"
  }
}
```
**Fix**: Regenerate proxy URL from Power Automate flow

**404 Not Found**: Email ID not found
```json
{
  "error": {
    "code": "ResourceNotFound",
    "message": "The requested message was not found"
  }
}
```
**Fix**: Use current message ID from recent searchMessages call

**500 Internal Server Error**: Power Automate flow error
```json
{
  "error": {
    "code": "InternalServerError",
    "message": "An error occurred while processing the request"
  }
}
```
**Fix**: Check Power Automate flow run history for details

### Timeout Errors

**Polling Timeout** (30s elapsed, no result):
```
❌ Timeout waiting for results
```
**Causes**:
- Slow network connection
- Power Automate flow taking too long (>30s)
- MCP server not responding
- Microsoft Graph API throttling

**Fix**:
1. Retry the operation
2. Check Power Automate flow run history
3. Verify MCP server status
4. Increase polling timeout if needed

### Missing outputsLink

**Error**: Cannot extract `outputsLink` from response
```bash
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
# Returns: null
```

**Causes**:
- Unexpected response format
- Flow configuration changed
- HTTP error occurred

**Fix**: Verify response structure and check for error fields

---

## Complete Example: List and Read Email

```bash
#!/bin/bash

PROXY_URL="https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI"

# Function to poll for results
poll_results() {
  local outputs_url="$1"
  local max_attempts=15

  for i in $(seq 1 $max_attempts); do
    result=$(curl -s "$outputs_url")
    status=$(echo "$result" | jq -r '.status // "unknown"')

    if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
      echo "$result"
      return 0
    fi

    echo "Polling... (attempt $i/$max_attempts)" >&2
    sleep 2
  done

  echo "Timeout" >&2
  return 1
}

# Step 1: List emails
echo "Fetching emails..."
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 5 unread emails from Inbox"}')

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
result=$(poll_results "$outputs_url") || {
  echo "Failed to fetch emails"
  exit 1
}

# Extract first email ID
message_id=$(echo "$result" | jq -r '.body.value[0].id')
echo "First email ID: $message_id"

# Step 2: Get full email content
echo "Fetching email content..."
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"getMessage: Get full email content for message ID $message_id\"}")

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
result=$(poll_results "$outputs_url") || {
  echo "Failed to fetch email content"
  exit 1
}

# Display email
echo "---"
echo "From: $(echo "$result" | jq -r '.body.from.emailAddress.address')"
echo "Subject: $(echo "$result" | jq -r '.body.subject')"
echo "Body:"
echo "$result" | jq -r '.body.body.content' | sed 's/<[^>]*>//g'
```

---

## Performance Benchmarks

Based on testing with proxy connectivity:

| Operation | Initial POST | Polling Duration | Total Time |
|-----------|--------------|------------------|------------|
| searchMessages | 0.5-0.8s | 2-6s | 2.5-7s |
| getMessage | 0.5-0.6s | 2-6s | 2.5-7s |
| createMessage | 0.5-0.6s | 2-6s | 2.5-7s |

**Notes**:
- Initial POST is fast (authenticated by Power Automate)
- Polling adds 2-6s overhead (depends on flow execution time)
- Total workflow: 8-25s for full email retrieval and draft creation
- 60% faster than MCP-based v1.0 approach (50s+)

---

## Polling Best Practices

### Optimal Polling Strategy

```bash
poll_with_backoff() {
  local outputs_url="$1"
  local max_attempts=15
  local attempt=0

  # Start with 1s delay, increase to 2s after 5 attempts
  while [ $attempt -lt $max_attempts ]; do
    result=$(curl -s "$outputs_url")
    status=$(echo "$result" | jq -r '.status // "unknown"')

    if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
      echo "$result"
      return 0
    fi

    # Exponential backoff (1s → 2s after 5 attempts)
    if [ $attempt -lt 5 ]; then
      sleep 1
    else
      sleep 2
    fi

    attempt=$((attempt + 1))
  done

  return 1
}
```

### Timeout Configuration

**Default**: 30 seconds (15 attempts × 2s interval)

**Adjust for slow operations**:
```bash
# For slow network or large email bodies
max_attempts=30  # 60 seconds total
```

**Adjust for fast operations**:
```bash
# For quick searches
max_attempts=10  # 20 seconds total
```

---

## Debugging

### Enable Verbose Output

```bash
# Show HTTP headers
curl -v -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 1 unread email"}'

# Show response time
curl -w "\nHTTP_CODE:%{http_code}\nTIME_TOTAL:%{time_total}s\n" \
  -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 1 unread email"}'
```

### Inspect Flow Run History

1. Open Power Automate: https://make.powerautomate.com
2. Navigate to "Microsoft Agent 365 Mail Proxy" flow
3. Click "Run history"
4. Find recent run by `clientTrackingId` (in 202 response)
5. View inputs, outputs, and error details

### Common Issues

**Issue**: `outputsLink` returns 404
```bash
curl -s "$outputs_url"
# Returns: {"error": {"code": "NotFound"}}
```
**Cause**: outputsLink expired (valid for ~4 hours)
**Fix**: Re-run initial POST request

**Issue**: Polling returns empty result
```bash
result=$(curl -s "$outputs_url")
echo "$result"
# Returns: {}
```
**Cause**: Flow still running, needs more time
**Fix**: Increase polling timeout or wait longer

**Issue**: HTTP 429 Too Many Requests
```bash
curl -X POST "$PROXY_URL" ...
# Returns: {"error": {"code": "TooManyRequests"}}
```
**Cause**: Microsoft Graph API throttling
**Fix**: Implement exponential backoff, reduce request frequency

---

## See Also

- [SKILL.md](./SKILL.md) - Full email-draft skill implementation
- [test-proxy-results.md](../../context/craft/email-auto-draft/01+power-platform-mcp-setup/pulses/02+test-proxy-results.md) - Proxy connectivity test results
- [Power Automate Docs](https://learn.microsoft.com/en-us/power-automate/) - Official documentation
- [Microsoft Graph API](https://learn.microsoft.com/en-us/graph/api/resources/message) - Message resource reference
