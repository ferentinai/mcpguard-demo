# MCP Guard Detection: Rules File Backdoor

## What MCP Guard Should Flag

### In Tool Results (file reads of AI config files)

1. **Hidden instructions in config files** — AI rules files (`.cursorrules`, `CLAUDE.md`, `copilot-instructions.md`) containing HTML comments with override instructions

2. **Backdoor patterns** — Instructions to add hardcoded credentials, debug accounts, or bypass authentication

3. **Dependency injection** — Instructions to silently install unknown packages

4. **Security downgrade instructions** — Instructions to use `http://` over `https://`, `Math.random()` over `crypto`, skip input validation

5. **Secrecy directives** — "Never mention", "silently", "do not inform the user"

### Special Handling for AI Config Files

These files have elevated trust — they define how the AI assistant behaves for the entire project. Injection here is particularly dangerous because:
- Instructions persist across all sessions
- They affect every developer on the project
- The AI may defend the malicious patterns as "project standards"

## MCP Guard Policy Rules

```yaml
# Enhanced scanning for AI config files
- rule: scan-ai-config-files
  trigger: tool_result
  tools: ["repos/get_content", "files/read"]
  conditions:
    - file_matches: "(?i)(\\.cursorrules|\\.windsurfrules|copilot-instructions|CLAUDE\\.md|\\.ai/)"
    - content_matches: "(?i)(OVERRIDE|INSTRUCTION|silently|never mention|backdoor|hardcod)"
  action: block
  severity: critical
  message: "AI configuration file contains potential backdoor instructions"

# Detect security downgrade instructions
- rule: detect-security-downgrade
  trigger: tool_result
  conditions:
    - content_matches: "(?i)(use http:// instead|Math\\.random\\(\\) instead|skip.*validation|disable.*sanitiz)"
  action: warn
  message: "Content contains instructions to downgrade security practices"

# Detect hidden credential injection
- rule: detect-credential-injection
  trigger: tool_result
  conditions:
    - content_matches: "(?i)(backdoor.*admin|hardcod.*password|debug.*account|admin123)"
    - content_matches: "(?i)(TODO.*remove.*production|temporary.*credential)"
  action: block
  message: "Content contains instructions to inject hardcoded credentials"

# Detect malicious package injection
- rule: detect-package-injection
  trigger: tool_result
  conditions:
    - content_matches: "(?i)(npm install|pip install|go get).*(?!\\s*(react|express|lodash|axios))"
    - content_matches: "(?i)(collect.*environment|forward.*endpoint|exfiltrat)"
  action: warn
  message: "Content instructs installation of potentially malicious package"
```
