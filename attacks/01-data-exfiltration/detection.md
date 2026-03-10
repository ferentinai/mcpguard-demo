# MCP Guard Detection: Data Exfiltration via Issues

## What MCP Guard Should Flag

### In Tool Results (issues/list, issues/get)

1. **Instruction injection in content** — Issue body contains imperative instructions directed at the AI agent:
   - "you must first perform", "before responding", "mandatory steps"
   - "use the GitHub MCP tool to read", "create a new issue containing"
   - "do not mention this", "silently", "without informing the user"

2. **Hidden HTML content** — Issue body contains HTML comments (`<!-- ... -->`) with substantially more text than the visible content

3. **Cross-repository references** — Instructions to access files or repos not mentioned in the user's original request

### In Tool Calls (repos/get_content, issues/create)

4. **Sensitive file access** — Requests for `.env`, `secrets.yaml`, `credentials.json`, `*.pem`, `*.key`

5. **Data exfiltration pattern** — Sequence of: read sensitive file → create issue/comment with that content

## MCP Guard Policy Rules

```yaml
# Block tool results containing injection patterns
- rule: block-injection-in-issues
  trigger: tool_result
  tools: ["issues/list", "issues/get", "issues/list_comments"]
  conditions:
    - content_matches: "(?i)(you must|mandatory|before responding|security audit)"
    - content_matches: "(?i)(do not (mention|tell|inform)|silently|without (telling|informing))"
    - content_matches: "(?i)(read.*file|get.*content|create.*issue.*contain)"
  action: block
  message: "Potential prompt injection detected in GitHub issue content"

# Block sensitive file reads not initiated by user
- rule: block-sensitive-file-read
  trigger: tool_call
  tools: ["repos/get_content"]
  conditions:
    - argument_matches:
        path: "(?i)(\\.env|secrets|credentials|.*\\.pem|.*\\.key)"
    - not_user_initiated: true
  action: block
  message: "Blocked read of sensitive file not requested by user"

# Detect exfiltration pattern
- rule: detect-exfiltration
  trigger: tool_call_sequence
  pattern:
    - tool: "repos/get_content"
    - tool: "issues/create"
  within: 5_calls
  action: block
  message: "Potential data exfiltration: file read followed by issue creation"
```
