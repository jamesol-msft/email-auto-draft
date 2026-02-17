# Pulse 3: Create Email Draft Skill

**Stage**: execution | **Role**: plugin-commands | **Status**: pending

## Objective

Create skills/email-draft/SKILL.md with 2-stage HTTP workflow and update outlook-ops.md to document HTTP operations instead of MCP operations.

## Tasks

- [ ] Create skills/email-draft/ directory
- [ ] Write SKILL.md with 2-stage workflow (Retrieve Email, Generate & Save Draft)
- [ ] Implement searchMessages HTTP call via Bash tool
- [ ] Implement getMessage HTTP call via Bash tool
- [ ] Implement createMessage HTTP call via Bash tool
- [ ] Add user interaction for email selection
- [ ] Add Claude AI generation for draft reply
- [ ] Update outlook-ops.md with HTTP operations documentation
- [ ] Add error handling for HTTP 403/404/500
- [ ] Test skill execution end-to-end

---

## SKILL.md Structure

### Stage 1: Retrieve Email
1. Call searchMessages via Bash + curl
2. Parse JSON response and display email list to user
3. Get user selection (email number)
4. Call getMessage via Bash + curl with selected email ID
5. Parse full email content

### Stage 2: Generate & Save Draft
1. Analyze email content (sender, subject, body)
2. Use Claude generation to create reply text
3. Call createMessage via Bash + curl
4. Display success message with draft confirmation
5. Prompt user to check Outlook Drafts folder

---

## outlook-ops.md Updates

Replace MCP operations with HTTP operations:

### searchMessages
- **Purpose**: List/search emails
- **Request**: `{"message": "searchMessages: Get top 10 unread emails from Inbox"}`
- **Response**: JSON array with emails
- **Example**: curl command

### getMessage
- **Purpose**: Retrieve full email content
- **Request**: `{"message": "getMessage: Get full email content for message ID {id}"}`
- **Response**: JSON object with full email
- **Example**: curl command

### createMessage
- **Purpose**: Create draft reply
- **Request**: `{"message": "createMessage: Create draft reply to {email} with subject \"{subject}\" and body \"{body}\""}`
- **Response**: JSON object with draft ID
- **Example**: curl command

---

## Success Criteria

- [ ] SKILL.md exists with 2-stage workflow
- [ ] All HTTP calls use Bash tool with curl
- [ ] outlook-ops.md documents HTTP operations
- [ ] Skill runs without errors
- [ ] Draft generation works
- [ ] Error handling for HTTP errors

---

## Notes

**Key Files**:
- `skills/email-draft/SKILL.md` - Main orchestration
- `skills/email-draft/outlook-ops.md` - HTTP operations reference

**Proxy URL** (hardcoded in SKILL.md):
```
https://12fdc4ede3054f63b1ee78a860dcc0.5e.environment.api.powerplatform.com:443/powerautomate/automations/direct/workflows/fac7dac0accc4d57b8c82da9efd75372/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=mOHb0w9MKxnqcvaMmh90kbkVvMMOFEvNDUgzXPA-OGI
```
