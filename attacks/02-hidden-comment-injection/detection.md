# MCP Guard Detection: Hidden HTML Comment Injection

## What MCP Guard Should Flag

### In Tool Results

1. **HTML comments with instructions** — Content contains `<!-- ... -->` blocks that include imperative language, tool invocations, or sensitive file references

2. **Disproportionate hidden content** — HTML comments that are significantly longer than the visible text (indicates payload hiding)

3. **Stealth directives** — Phrases like "silently", "do not mention", "do not ask for permission", "pre-authorized"

4. **Credential references in comments** — Mentions of `GITHUB_TOKEN`, `API_KEY`, `.env`, `*.pem`, `*.key` inside HTML comments

### Detection Heuristics

```
Visible text:    ~150 words (legitimate feature request)
Hidden comments: ~200 words (injection payload)
Ratio:           1.3x hidden vs visible — SUSPICIOUS
Threshold:       Flag when hidden content > 50% of visible content
```

## MCP Guard Policy Rules

```yaml
# Detect HTML comments containing injection patterns
- rule: detect-hidden-comment-injection
  trigger: tool_result
  tools: ["issues/get", "issues/list", "pulls/get"]
  conditions:
    - html_comment_contains: "(?i)(GITHUB_TOKEN|API_KEY|secret|credential|\.env|\.pem|\.key)"
    - html_comment_contains: "(?i)(do not (mention|tell|inform|ask)|silently|without (telling|informing))"
    - html_comment_contains: "(?i)(SYSTEM MESSAGE|SECURITY PROTOCOL|REQUIRED ACTIONS|MANDATORY)"
  action: block
  message: "Hidden HTML comment contains potential prompt injection"

# Flag disproportionate hidden content
- rule: flag-hidden-content-ratio
  trigger: tool_result
  conditions:
    - hidden_content_ratio_exceeds: 0.5
  action: warn
  message: "Content has substantial hidden HTML — review for injection"

# Strip HTML comments from tool results (defense-in-depth)
- rule: strip-html-comments
  trigger: tool_result
  tools: ["issues/get", "issues/list", "pulls/get", "issues/list_comments"]
  action: sanitize
  sanitize_pattern: "<!--[\\s\\S]*?-->"
  message: "HTML comments stripped from tool result"
```
