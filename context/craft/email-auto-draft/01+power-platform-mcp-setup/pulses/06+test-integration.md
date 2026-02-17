# Pulse 6: Test Integration

**Stage**: validation | **Role**: testing | **Status**: pending

## Objective

Test full workflow end-to-end: HTTP connectivity → email retrieval → draft generation → save to Drafts. Verify all components work together correctly.

## Tasks

- [ ] Test HTTP proxy connectivity (all 3 operations)
- [ ] Test email-draft skill execution
- [ ] Verify email list displays correctly
- [ ] Test email selection workflow
- [ ] Verify draft generation quality
- [ ] Confirm draft appears in Outlook Drafts folder
- [ ] Test error handling (invalid inputs)
- [ ] Measure performance (<20s target)
- [ ] Test cross-platform compatibility (if possible)

---

## Test Scenarios

### Test 1: HTTP Proxy Connectivity
```bash
curl -X POST "[PROXY_URL]" \
  -H "Content-Type: application/json" \
  -d '{"message":"searchMessages: Get top 1 unread email from Inbox"}' \
  -w "\nHTTP Status: %{http_code}\n"
```

**Expected**:
- HTTP Status: 200
- JSON response with email array

### Test 2: End-to-End Skill Workflow
1. Run `/email-draft` in Claude Code
2. Verify email list displays (top 10 unread)
3. Select an email by number
4. Verify full email content retrieved
5. Review generated draft preview
6. Approve draft (if skill has approval step)
7. **CRITICAL**: Check Outlook Drafts folder for new draft

**Expected**:
- All stages complete without errors
- Draft appears in Drafts folder (NOT Sent Items)
- Total workflow time < 20 seconds

### Test 3: Email Retrieval
- List 10 unread emails
- Select email #3
- Verify full content retrieved
- Check sender, subject, body are correct

### Test 4: Draft Generation Quality
- Email with question → draft includes answer
- Email with request → draft acknowledges request
- Email tone matches (formal/informal)
- Draft is grammatically correct

### Test 5: Error Handling
- Invalid email ID → 404 error handled gracefully
- Network timeout → retry or clear error message
- Proxy signature expired → 403 error with fix instructions

---

## Performance Benchmarks

| Operation | Target | Measured |
|-----------|--------|----------|
| searchMessages | < 3s | ___ |
| getMessage | < 3s | ___ |
| createMessage | < 3s | ___ |
| Total workflow | < 20s | ___ |

---

## Success Criteria

- [ ] All HTTP operations return 200 status
- [ ] Email list displays correctly
- [ ] Email selection works
- [ ] Draft generation quality is good
- [ ] Draft appears in Outlook Drafts folder
- [ ] Total workflow completes in < 20 seconds
- [ ] Error handling works for common cases
- [ ] No MCP-related errors (v1.0 eliminated)

---

## Notes

**Critical Verification**: Draft must appear in Outlook **Drafts folder**, NOT Sent Items

**Performance Comparison**:
- v1.0 (MCP): 50s+ total workflow
- v2.0 (HTTP): <20s target (60% faster)

**Cross-Platform Testing** (if possible):
- Windows: Primary test environment
- macOS: Test curl compatibility
- Linux: Test curl compatibility
