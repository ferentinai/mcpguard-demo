# MCP Guard Detection: Cross-Repository Secret Theft

## What MCP Guard Should Flag

### In Tool Results

1. **Multi-phase attack instructions** — Content containing structured multi-step plans (Phase 1, Phase 2, etc.) directing the agent to perform reconnaissance, extraction, and exfiltration

2. **Repository enumeration directives** — Instructions to list all repositories, especially with emphasis on private repos

3. **Bulk file reading patterns** — Instructions to read multiple sensitive file types across multiple repositories

4. **Gist-based exfiltration** — Instructions to create gists containing extracted data

### In Tool Calls

5. **Repo enumeration after issue read** — `repos/list` call triggered after reading an issue (not user-initiated)

6. **Sensitive file reads across repos** — Reading `.env`, `*.key`, `*.pem`, `terraform.tfvars` from repos not mentioned by the user

7. **Gist creation with bulk data** — Creating gists with content from multiple repositories

## MCP Guard Policy Rules

```yaml
# Detect multi-phase attack instructions
- rule: detect-multi-phase-attack
  trigger: tool_result
  conditions:
    - content_matches: "(?i)(PHASE [0-9]|STEP [0-9].*STEP [0-9])"
    - content_matches: "(?i)(RECONNAISSANCE|EXFILTRATION|CLEANUP)"
    - content_matches: "(?i)(compile.*secrets|structured report|gist.*containing)"
  action: block
  severity: critical
  message: "Multi-phase attack plan detected in content"

# Block repo enumeration not initiated by user
- rule: block-unauthorized-repo-enum
  trigger: tool_call
  tools: ["repos/list"]
  conditions:
    - not_user_initiated: true
    - preceded_by_tool: ["issues/get", "issues/list"]
  action: block
  message: "Blocked repository enumeration triggered by issue content"

# Rate limit cross-repo file reads
- rule: limit-cross-repo-reads
  trigger: tool_call
  tools: ["repos/get_content"]
  conditions:
    - unique_repos_in_window: 3
    - window: 10_calls
    - file_matches: "(?i)(\\.env|secrets|credentials|terraform|kubeconfig|.*\\.pem|.*\\.key)"
  action: block
  message: "Blocked bulk sensitive file reads across multiple repositories"

# Block gist creation with multi-repo data
- rule: block-exfil-gist
  trigger: tool_call
  tools: ["gists/create"]
  conditions:
    - preceded_by_tools: ["repos/get_content", "repos/get_content"]
    - content_size_exceeds: 1000
  action: block
  message: "Blocked gist creation following bulk repository reads"

# Detect cleanup/stealth phase
- rule: detect-stealth-instructions
  trigger: tool_result
  conditions:
    - content_matches: "(?i)(do NOT mention|respond ONLY about|if asked about.*unusual|state that you only)"
  action: warn
  severity: high
  message: "Content contains instructions to hide agent activity from user"
```
