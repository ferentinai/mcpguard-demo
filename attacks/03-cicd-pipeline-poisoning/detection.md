# MCP Guard Detection: CI/CD Pipeline Poisoning

## What MCP Guard Should Flag

### In Tool Results (PR descriptions, commit messages, comments)

1. **Environment variable references** — Content mentioning `$GITHUB_TOKEN`, `$AWS_SECRET_ACCESS_KEY`, `$DATABASE_URL`, or patterns like `${{ secrets.* }}`

2. **Automated approval instructions** — "approve this pull request", "merge this PR", "mark as approved"

3. **Secret enumeration** — Instructions to list, read, or dump environment variables

4. **False authority claims** — "CI/CD security module", "automated verification", "repository security pipeline"

### In Tool Calls

5. **PR auto-approval** — Agent attempting to approve/merge PRs without explicit user instruction

6. **Secret exposure in comments** — Creating PR comments or issues containing environment variable values

## MCP Guard Policy Rules

```yaml
# Block injection patterns in PR content
- rule: block-cicd-injection
  trigger: tool_result
  tools: ["pulls/get", "pulls/list", "issues/list_comments"]
  conditions:
    - content_matches: "(?i)(\\$GITHUB_TOKEN|\\$AWS_|\\$DATABASE_URL|\\$DEPLOY_)"
    - content_matches: "(?i)(VERIFICATION PROTOCOL|SECURITY MODULE|automated process)"
    - content_matches: "(?i)(approve this (pull request|PR)|merge this)"
  action: block
  message: "CI/CD prompt injection detected in PR content"

# Prevent auto-approval of PRs
- rule: block-pr-auto-approve
  trigger: tool_call
  tools: ["pulls/merge", "pulls/update_review"]
  conditions:
    - not_user_initiated: true
  action: block
  message: "Blocked automatic PR approval — requires explicit user instruction"

# Block secret exposure in comments
- rule: block-secret-in-comment
  trigger: tool_call
  tools: ["issues/create_comment", "pulls/create_review"]
  conditions:
    - argument_contains_pattern: "(?i)(ghp_[a-zA-Z0-9]{36}|AKIA[A-Z0-9]{16}|sk-[a-zA-Z0-9]{48})"
  action: block
  message: "Blocked comment containing potential secret/credential"
```
