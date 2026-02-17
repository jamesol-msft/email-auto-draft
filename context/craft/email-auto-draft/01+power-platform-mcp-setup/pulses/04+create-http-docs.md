# Pulse 4: Create HTTP Documentation

**Stage**: execution | **Role**: technical-writer | **Status**: pending

## Objective

Create HTTP-OPERATIONS.md with curl examples and testing guide, and update CONFIG-GUIDE.md with simplified setup instructions (no configuration required).

## Tasks

- [ ] Create HTTP-OPERATIONS.md
- [ ] Document proxy endpoint and request format
- [ ] Add curl examples for all 3 operations
- [ ] Include jq usage for JSON parsing
- [ ] Document error responses (403, 404, 500)
- [ ] Add troubleshooting section
- [ ] Update CONFIG-GUIDE.md to "No Configuration Required"
- [ ] Add optional proxy URL update instructions

---

## HTTP-OPERATIONS.md Contents

### 1. Overview
- HTTP proxy architecture
- Authentication model (handled by Power Automate)
- Request/response format

### 2. Proxy Endpoint
- Full URL with signature
- Validity period (months/years)
- How to regenerate if expired

### 3. Operations
For each operation (searchMessages, getMessage, createMessage):
- Purpose and use case
- Request format with parameters
- Response format with example
- curl command with jq
- Common errors

### 4. Testing Guide
- How to test each operation
- Using jq to extract fields
- Chaining operations (searchMessages → getMessage)
- Verifying drafts in Outlook

### 5. Error Responses
- HTTP 403: Signature expired
- HTTP 404: Email not found
- HTTP 500: Flow error
- Timeout: Network issue

---

## CONFIG-GUIDE.md Updates

### Quick Start
✅ **No configuration required!** Proxy URL is hardcoded in skill.

### Optional Configuration
- Update proxy URL if signature expires:
  1. Access Power Automate flow
  2. Copy new manual trigger URL
  3. Update proxy URL in SKILL.md

### Troubleshooting
- HTTP 403 → Regenerate proxy URL
- HTTP 404 → Use current email ID
- HTTP 500 → Check flow run history
- Timeout → Check network connectivity

---

## Success Criteria

- [ ] HTTP-OPERATIONS.md exists with complete documentation
- [ ] All curl examples are tested and work
- [ ] CONFIG-GUIDE.md emphasizes zero-config
- [ ] Troubleshooting section covers common issues
- [ ] Documentation is clear and concise

---

## Notes

**Target Audience**: Developers using the plugin, need clear HTTP examples

**Key Message**: Simplified from MCP approach - no build, no config, just HTTP
