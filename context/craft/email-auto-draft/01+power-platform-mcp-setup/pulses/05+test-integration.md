# Pulse 5: test-integration

**Stage**: validation | **Role**: testing | **Status**: pending

## Objective

Test full workflow: MCP connectivity → Outlook connection → email retrieval → draft generation → save

## Tasks

### Integration Tests (MCP Connectivity)
- [ ] Test MCP server responds to tools/list
- [ ] Test Find-PP-Connection-by-connectorName with missing connection
- [ ] Test Create-PP-Connection-by-connectorName (interactive OAuth flow)
- [ ] Test Get-PP-Connector-Operations returns Office 365 operations
- [ ] Test Invoke-PP-Connector-Action with valid connection ID

### E2E Tests (Full Email Workflow)
- [ ] Install plugin via `claude plugin install .`
- [ ] Verify plugin shows in `claude plugin list`
- [ ] Run `/email-draft` command
- [ ] Complete OAuth authentication flow
- [ ] Verify unread emails list displays correctly
- [ ] Select email and verify full content retrieved
- [ ] Verify AI-generated reply is appropriate for email context
- [ ] Confirm draft saved to Outlook Drafts folder (check in Outlook client)
- [ ] Verify no email was sent (check Sent Items)
- [ ] Measure end-to-end time (target: <3 minutes)

### Error Handling Tests
- [ ] Test with no internet connection (network error)
- [ ] Test with invalid tenant ID (auth error)
- [ ] Test with revoked OAuth consent (permission error)
- [ ] Test with non-existent email ID (not found error)
- [ ] Test cancellation at each stage (user abort)

### Negative Test Cases
- [ ] Test with invalid email format in draft
- [ ] Test with empty email body
- [ ] Test with very long email (>10KB)
- [ ] Test token expiry during operation

## Success Criteria

- All integration tests pass
- E2E workflow completes successfully in <3 minutes
- Draft appears in Outlook Drafts folder
- NO emails sent automatically
- Error handling provides actionable user guidance
- Cancellation works at all stages
