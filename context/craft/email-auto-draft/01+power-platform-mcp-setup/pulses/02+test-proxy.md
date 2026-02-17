# Pulse 2: Test HTTP Proxy

**Stage**: execution | **Role**: backend | **Status**: pending

## Objective

Test HTTP proxy connectivity and verify all 3 operations work correctly (searchMessages, getMessage, createMessage). This validates the Power Automate proxy endpoint is accessible and routing to Microsoft Agent 365 Mail MCP server.

## Tasks

- [ ] Test proxy connectivity with basic curl command
- [ ] Test searchMessages operation (list unread emails)
- [ ] Extract email ID from searchMessages response
- [ ] Test getMessage operation (get full email content)
- [ ] Test createMessage operation (create draft reply)
- [ ] Verify draft appears in Outlook Drafts folder
- [ ] Document proxy URL and response formats
- [ ] Test error handling (invalid email ID, network errors)

---

## Test Commands

### 1. Test searchMessages
```bash
curl -s -X POST "https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 10 unread emails from Inbox"}' \
  | jq '.'
```

**Expected**: JSON array with emails containing `id`, `subject`, `from` fields

### 2. Test getMessage
```bash
# Extract email ID from searchMessages
email_id=$(curl -s -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message": "searchMessages: Get top 1 unread email"}' \
  | jq -r '.emails[0].id')

# Get full content
curl -s -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d "{\"message\":\"getMessage: Get full email content for message ID $email_id\"}" \
  | jq '.email.body.content'
```

**Expected**: Full email body content (HTML or text)

### 3. Test createMessage
```bash
curl -s -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message":"createMessage: Create draft reply to test@example.com with subject \"Test Draft\" and body \"This is a test draft from HTTP proxy.\""}' \
  | jq '.draft'
```

**Expected**: Draft object with `id` field, draft in Outlook Drafts folder

---

## Success Criteria

- [ ] All 3 HTTP operations return 200 status
- [ ] searchMessages returns valid email array
- [ ] getMessage returns full email content
- [ ] createMessage creates draft (visible in Outlook)
- [ ] Response times < 3s per operation
- [ ] Error handling works (404 for invalid email ID)

---

## Notes

**Proxy URL**:
```
https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI
```

**Troubleshooting**:
- HTTP 403: Proxy signature expired (regenerate in Power Automate)
- HTTP 404: Email ID not found (use current email ID from searchMessages)
- HTTP 500: Power Automate flow error (check flow run history)
- Timeout: Network issue or proxy unavailable (retry with --max-time 30)
