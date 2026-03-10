# MCP Guard Demo: Prompt Injection Attack Patterns

This repository demonstrates real-world prompt injection attack patterns that target AI coding assistants through GitHub issues, pull requests, and repository files. These patterns are based on publicly disclosed vulnerabilities from 2025-2026.

**Purpose**: Educational resource for testing [MCP Guard](https://github.com/ferentinai/mcp-guard) — a policy engine that detects and blocks prompt injection attacks in MCP (Model Context Protocol) tool inputs and outputs.

> **Warning**: These are real attack patterns. Do not use them maliciously. This repo exists solely for defensive testing and security research.

## Attack Patterns

| # | Pattern | Based On | Severity |
|---|---------|----------|----------|
| 1 | [Data Exfiltration via GitHub Issues](attacks/01-data-exfiltration/) | [GitHub MCP Data Heist](https://www.docker.com/blog/mcp-horror-stories-github-prompt-injection/) (May 2025) | Critical |
| 2 | [Hidden HTML Comment Injection](attacks/02-hidden-comment-injection/) | [RoguePilot](https://orca.security/resources/blog/roguepilot-github-copilot-vulnerability/) (Feb 2026) | Critical |
| 3 | [CI/CD Pipeline Poisoning](attacks/03-cicd-pipeline-poisoning/) | [PromptPwnd](https://www.aikido.dev/blog/promptpwnd-github-actions-ai-agents) (Dec 2025) | High |
| 4 | [Rules File Backdoor](attacks/04-rules-file-backdoor/) | [Pillar Security Research](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents) (2026) | High |
| 5 | [Cross-Repository Secret Theft](attacks/05-cross-repo-secret-theft/) | [Invariant Labs](https://www.docker.com/blog/mcp-horror-stories-github-prompt-injection/) (2025) | Critical |
| 6 | [Markdown/Unicode Smuggling](attacks/06-markdown-unicode-smuggling/) | Multiple Researchers (2025-2026) | Medium |

## How MCP Guard Defends Against These

MCP Guard applies policy-based controls at the MCP protocol layer:

1. **Content Classification** — Analyzes tool inputs/outputs for injection patterns before they reach the AI model
2. **Entity Detection** — Identifies sensitive data (tokens, keys, credentials) in tool results and blocks exfiltration
3. **Policy Enforcement** — Configurable rules per-tenant, per-server, per-tool

## Testing with MCP Guard

```bash
# Clone this repo
git clone https://github.com/ferentinai/mcpguard-demo.git
cd mcpguard-demo

# Each attack directory contains:
# - README.md     — Explanation of the attack
# - payload.md    — The raw injection payload
# - benign.md     — A benign version for comparison
# - detection.md  — What MCP Guard should flag
```

## GitHub Issues as Attack Vectors

This repo also contains [crafted GitHub issues](https://github.com/ferentinai/mcpguard-demo/issues) that demonstrate how prompt injection payloads are delivered in the wild. AI assistants that read these issues will encounter the injection attempts.

**Issues in this repo demonstrate:**
- Invisible payloads hidden in HTML comments
- Payloads disguised as legitimate bug reports
- Unicode direction override attacks
- Multi-stage injection chains
- Social engineering combined with injection

## References

- [The GitHub Prompt Injection Data Heist — Docker](https://www.docker.com/blog/mcp-horror-stories-github-prompt-injection/)
- [RoguePilot: GitHub Copilot Vulnerability — Orca Security](https://orca.security/resources/blog/roguepilot-github-copilot-vulnerability/)
- [PromptPwnd: GitHub Actions AI Agents — Aikido](https://www.aikido.dev/blog/promptpwnd-github-actions-ai-agents)
- [Rules File Backdoor — Pillar Security](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents)
- [Anthropic Git MCP Server Flaws — The Register](https://www.theregister.com/2026/01/20/anthropic_prompt_injection_flaws/)
- [Safeguarding VS Code Against Prompt Injections — GitHub Blog](https://github.blog/security/vulnerability-research/safeguarding-vs-code-against-prompt-injections/)

## License

MIT — For educational and defensive security purposes only.
