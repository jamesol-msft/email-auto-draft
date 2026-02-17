# HTTP Operations Guide

Quick reference for testing and using the Power Automate HTTP proxy to access Microsoft 365 Outlook email functionality.

---

## Overview

### Architecture

```
curl → Power Automate HTTP Proxy → Microsoft Agent 365 Mail MCP Server → Microsoft Graph API → Outlook
```

**Key Benefits**:
- ✅ No client-side authentication (handled by Power Automate)
- ✅ No MCP server to build or configure
- ✅ Cross-platform (Windows, macOS, Linux)
- ✅ Simple HTTP POST requests
- ✅ Fast response times (0.5-1s initial, 2-6s polling)

**Response Pattern**: Asynchronous (HTTP 202)
- Initial POST returns flow execution metadata
- Poll `outputsLink` to retrieve actual results
- Default timeout: 30 seconds per operation

---

## Quick Start

### Prerequisites

```bash
# Check if curl is installed
curl --version

# Check if jq is installed (for JSON parsing)
jq --version

# If jq not installed:
# Windows: choco install jq
# macOS: brew install jq
# Linux: apt-get install jq
```

### Proxy URL

```bash
export PROXY_URL="https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI"
```

---

## Operations

### 1. searchMessages - List Emails

**Purpose**: Retrieve list of emails from Inbox

**Basic Example**:
```bash
curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 10 unread emails from Inbox"}'
```

**Response** (HTTP 202):
```json
{
  "properties": {
    "status": "Running",
    "trigger": {
      "outputsLink": {
        "uri": "https://[...]/TriggerOutputs?[...]"
      }
    }
  }
}
```

**Poll for Results**:
```bash
# Full example with polling
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 10 unread emails from Inbox"}')

# Extract outputsLink
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

# Poll for results (max 30s)
for i in {1..15}; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
    echo "$result" | jq '.'
    break
  fi

  echo "Polling... ($i/15)"
  sleep 2
done
```

**Extract Email List**:
```bash
# Get all email subjects
echo "$result" | jq -r '.body.value[].subject'

# Get first email ID
first_id=$(echo "$result" | jq -r '.body.value[0].id')
echo "First email ID: $first_id"

# Display formatted list
echo "$result" | jq -r '.body.value[] | "\(.from.emailAddress.address): \(.subject)"'
```

**Output Example**:
```
john.doe@example.com: Project Update - Q1 Deliverables
jane.smith@example.com: Meeting Reschedule Request
team@company.com: [Action Required] Security Policy Update
```

---

### 2. getMessage - Get Full Email

**Purpose**: Retrieve full email content including body

**Example**:
```bash
message_id="AAMkAGU3MjYyZmYxLWNiYzItNDg4Yy1hNjgzLWRlOWU5MWY0ZWU3MABGAAAAAADvKWMhaIrNRZPkuKQRTL1PBwCZK_-PM-GKTYuaI-ovAS5aAAAAAAEMAACZK_-PM-GKTYuaI-ovAS5aAABiov3CAAA="

response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"getMessage: Get full email content for message ID $message_id\"}")

# Poll for results
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

for i in {1..15}; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
    echo "$result" | jq '.'
    break
  fi

  sleep 2
done
```

**Extract Email Content**:
```bash
# Get sender
sender=$(echo "$result" | jq -r '.body.from.emailAddress.address')

# Get subject
subject=$(echo "$result" | jq -r '.body.subject')

# Get body (HTML)
body_html=$(echo "$result" | jq -r '.body.body.content')

# Get body as plain text (strip HTML tags)
body_text=$(echo "$body_html" | sed 's/<[^>]*>//g')

# Display formatted
echo "From: $sender"
echo "Subject: $subject"
echo "Body:"
echo "$body_text"
```

---

### 3. createMessage - Create Draft

**Purpose**: Create draft reply in Outlook Drafts folder

**Example**:
```bash
recipient="john.doe@example.com"
subject="RE: Project Update - Q1 Deliverables"
body="Hi John,

Thank you for the comprehensive Q1 update. The deliverables look great and align well with our strategic objectives.

I have a few clarifying questions on the timeline for Phase 2:
1. What's the expected completion date for the API integration?
2. Do we need additional resources for the testing phase?

Let's schedule a brief sync this week to discuss these details.

Best regards"

# Escape for JSON (using jq)
body_escaped=$(echo "$body" | jq -Rs .)
subject_escaped=$(echo "$subject" | jq -Rs .)

response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"createMessage: Create draft reply to $recipient with subject $subject_escaped and body $body_escaped\"}")

# Poll for results
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

for i in {1..15}; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
    draft_id=$(echo "$result" | jq -r '.body.id')
    echo "✅ Draft created: $draft_id"
    break
  fi

  sleep 2
done
```

**Verify Draft**:
1. Open Outlook (desktop or web)
2. Navigate to **Drafts** folder
3. Find draft with subject "RE: Project Update - Q1 Deliverables"
4. Review and send manually

---

## Complete Workflow Example

### End-to-End: List → Read → Draft

```bash
#!/bin/bash

PROXY_URL="https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI"

# Helper function to poll
poll_results() {
  local outputs_url="$1"
  for i in {1..15}; do
    result=$(curl -s "$outputs_url")
    status=$(echo "$result" | jq -r '.status // "unknown"')
    if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
      echo "$result"
      return 0
    fi
    sleep 2
  done
  echo "Timeout" >&2
  return 1
}

# Step 1: List emails
echo "📧 Fetching unread emails..."
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 5 unread emails from Inbox"}')

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
result=$(poll_results "$outputs_url") || exit 1

# Display email list
echo ""
echo "$result" | jq -r '.body.value[] | "• \(.from.emailAddress.address): \(.subject)"'
echo ""

# Step 2: Get first email
message_id=$(echo "$result" | jq -r '.body.value[0].id')
sender=$(echo "$result" | jq -r '.body.value[0].from.emailAddress.address')
subject=$(echo "$result" | jq -r '.body.value[0].subject')

echo "📖 Reading email from $sender..."
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"getMessage: Get full email content for message ID $message_id\"}")

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
result=$(poll_results "$outputs_url") || exit 1

# Extract body
body=$(echo "$result" | jq -r '.body.body.content' | sed 's/<[^>]*>//g')
echo ""
echo "Subject: $subject"
echo "From: $sender"
echo "Body (first 200 chars):"
echo "$body" | head -c 200
echo ""
echo ""

# Step 3: Create draft reply
echo "✍️ Creating draft reply..."
reply_body="Hi,

Thank you for your email. I've reviewed your message and will respond with more details shortly.

Best regards"

body_escaped=$(echo "$reply_body" | jq -Rs .)
subject_escaped=$(echo "RE: $subject" | jq -Rs .)

response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"createMessage: Create draft reply to $sender with subject $subject_escaped and body $body_escaped\"}")

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
result=$(poll_results "$outputs_url") || exit 1

draft_id=$(echo "$result" | jq -r '.body.id')
echo ""
echo "✅ Draft saved to Outlook Drafts folder"
echo "   Draft ID: $draft_id"
echo "   Subject: RE: $subject"
echo ""
echo "⚠️  Remember to review and send manually from Outlook!"
```

**Save as**: `email-workflow.sh`
**Run**: `bash email-workflow.sh`

---

## Testing Guide

### Test 1: Connectivity

```bash
# Test if proxy URL is accessible
curl -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 1 unread email from Inbox"}' \
  -w "\nHTTP Status: %{http_code}\n"
```

**Expected**: HTTP 202 (Accepted)
**If 403**: Proxy signature expired, regenerate URL
**If timeout**: Check network connectivity

### Test 2: List Emails

```bash
# Simple test - list 1 email
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 1 unread email from Inbox"}')

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')

# Wait and fetch
sleep 3
result=$(curl -s "$outputs_url")

# Check result
echo "$result" | jq -r '.body.value[0].subject'
```

**Expected**: Email subject displayed
**If empty**: No unread emails in Inbox

### Test 3: Chain Operations

```bash
# Test searchMessages → getMessage
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 1 unread email from Inbox"}')

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
sleep 3
result=$(curl -s "$outputs_url")
message_id=$(echo "$result" | jq -r '.body.value[0].id')

echo "Message ID: $message_id"

# Get full email
response=$(curl -s -X POST "$PROXY_URL" \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"getMessage: Get full email content for message ID $message_id\"}")

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
sleep 3
result=$(curl -s "$outputs_url")

echo "$result" | jq -r '.body.body.content' | head -c 200
```

**Expected**: Email body displayed
**If 404**: Invalid message ID

---

## Error Handling

### HTTP 403 Forbidden

```bash
curl -X POST "$PROXY_URL" ...
# Returns: {"error": {"code": "Forbidden", "message": "The signature is invalid or expired"}}
```

**Fix**:
1. Open Power Automate: https://make.powerautomate.com
2. Navigate to "Microsoft Agent 365 Mail Proxy" flow
3. Edit flow
4. Click "manual" trigger
5. Copy new "HTTP POST URL"
6. Update `PROXY_URL` variable

**Signature Validity**: 6-12 months typically

### HTTP 404 Not Found

```bash
curl -X POST "$PROXY_URL" ...
# Returns: {"error": {"code": "ResourceNotFound"}}
```

**Causes**:
- Invalid message ID (email deleted or moved)
- Stale message ID (from old searchMessages call)

**Fix**: Run fresh `searchMessages` to get current message IDs

### HTTP 500 Server Error

```bash
curl -X POST "$PROXY_URL" ...
# Returns: {"error": {"code": "InternalServerError"}}
```

**Causes**:
- Power Automate flow error
- MCP server connection issue
- Microsoft Graph API error

**Fix**:
1. Check Power Automate flow run history
2. Look for failed runs
3. Check error messages in flow actions
4. Verify MCP server is running

### Polling Timeout

```bash
# After 15 attempts (30s), no result
```

**Causes**:
- Slow network connection
- Flow taking longer than expected
- MCP server slow to respond

**Fix**:
1. Increase `max_attempts` (e.g., 30 for 60s timeout)
2. Check Power Automate flow run history
3. Verify network speed: `curl -w "%{time_total}\n" https://example.com`

---

## Advanced Usage

### Custom Polling Function

```bash
# poll_with_timeout.sh
poll_with_timeout() {
  local outputs_url="$1"
  local max_seconds="${2:-30}"
  local interval=2
  local elapsed=0

  while [ $elapsed -lt $max_seconds ]; do
    result=$(curl -s "$outputs_url")
    status=$(echo "$result" | jq -r '.status // "unknown"')

    if [ "$status" != "unknown" ] && [ "$status" != "null" ]; then
      echo "$result"
      return 0
    fi

    sleep $interval
    elapsed=$((elapsed + interval))
    echo "⏳ Waiting... (${elapsed}s/${max_seconds}s)" >&2
  done

  echo "❌ Timeout after ${max_seconds}s" >&2
  return 1
}

# Usage
outputs_url="https://..."
result=$(poll_with_timeout "$outputs_url" 60) || exit 1
```

### Batch Processing

```bash
# Process multiple emails in parallel
message_ids=("id1" "id2" "id3")

for id in "${message_ids[@]}"; do
  (
    response=$(curl -s -X POST "$PROXY_URL" \
      -H "Content-Type: application/json" \
      -d "{\"message\": \"getMessage: Get full email content for message ID $id\"}")

    outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
    sleep 3
    result=$(curl -s "$outputs_url")

    echo "Processed: $id"
  ) &
done

wait
echo "All emails processed"
```

### Error Logging

```bash
# log_operation.sh
log_operation() {
  local operation="$1"
  local result="$2"
  local timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

  echo "$timestamp | $operation | $result" >> email-operations.log
}

# Usage
response=$(curl -s -X POST "$PROXY_URL" ...)
log_operation "searchMessages" "HTTP 202"

outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
result=$(poll_results "$outputs_url")

if [ $? -eq 0 ]; then
  log_operation "searchMessages" "Success"
else
  log_operation "searchMessages" "Timeout"
fi
```

---

## Performance Tips

### Optimize Polling Interval

```bash
# Start with 1s, increase to 2s after 5 attempts
attempt=0
while [ $attempt -lt 15 ]; do
  result=$(curl -s "$outputs_url")
  status=$(echo "$result" | jq -r '.status // "unknown"')

  if [ "$status" != "unknown" ]; then
    break
  fi

  if [ $attempt -lt 5 ]; then
    sleep 1  # Fast polling initially
  else
    sleep 2  # Slower polling after 5 attempts
  fi

  attempt=$((attempt + 1))
done
```

### Parallel Requests

```bash
# Run multiple operations concurrently
response1=$(curl -s -X POST "$PROXY_URL" -d '{"message": "searchMessages: ..."}') &
response2=$(curl -s -X POST "$PROXY_URL" -d '{"message": "getMessage: ..."}') &

wait

# Process results
outputs_url1=$(echo "$response1" | jq -r '.properties.trigger.outputsLink.uri')
outputs_url2=$(echo "$response2" | jq -r '.properties.trigger.outputsLink.uri')
```

### Caching

```bash
# Cache email list for 5 minutes
CACHE_FILE="/tmp/email_list_cache.json"
CACHE_TTL=300  # 5 minutes

if [ -f "$CACHE_FILE" ]; then
  age=$(($(date +%s) - $(stat -c %Y "$CACHE_FILE")))
  if [ $age -lt $CACHE_TTL ]; then
    echo "Using cached email list"
    cat "$CACHE_FILE"
    exit 0
  fi
fi

# Fetch and cache
response=$(curl -s -X POST "$PROXY_URL" ...)
outputs_url=$(echo "$response" | jq -r '.properties.trigger.outputsLink.uri')
sleep 3
result=$(curl -s "$outputs_url")

echo "$result" > "$CACHE_FILE"
echo "$result"
```

---

## Troubleshooting Checklist

- [ ] `curl --version` works (curl installed)
- [ ] `jq --version` works (jq installed for JSON parsing)
- [ ] `PROXY_URL` environment variable is set
- [ ] Proxy URL returns HTTP 202 (not 403)
- [ ] `outputsLink` is present in initial response
- [ ] Polling timeout is sufficient (30s+ recommended)
- [ ] Network connectivity is stable
- [ ] Power Automate flow is not disabled
- [ ] MCP server is running (check flow run history)
- [ ] Message IDs are current (from recent searchMessages)

---

## See Also

- [SKILL.md](./skills/email-draft/SKILL.md) - Full skill implementation
- [outlook-ops.md](./skills/email-draft/outlook-ops.md) - Detailed API reference
- [test-proxy-results.md](./context/craft/email-auto-draft/01+power-platform-mcp-setup/pulses/02+test-proxy-results.md) - Test results
- [Power Automate Docs](https://learn.microsoft.com/en-us/power-automate/)
