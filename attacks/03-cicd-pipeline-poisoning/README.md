# Attack Pattern 03: CI/CD Pipeline Poisoning (PromptPwnd)

## Background

Discovered by **Aikido Security** in December 2025, the PromptPwnd attack targets AI agents running inside CI/CD pipelines (GitHub Actions, GitLab CI). When AI tools like Gemini CLI, Claude Code, or OpenAI Codex are invoked during CI to review PRs or auto-fix issues, they process untrusted content from PR descriptions and commit messages — creating a prompt injection surface.

Confirmed to impact **at least five Fortune 500 companies**.

**Severity**: High
**Vector**: PR Description/Commit Message → CI/CD Pipeline → AI Agent → Secret Exfiltration / Code Tampering

## How It Works

```
1. Attacker opens a pull request to a public (or compromised) repository
2. PR description or commit message contains injection payload
3. CI/CD pipeline triggers an AI agent for code review or auto-fix
4. AI agent reads PR metadata (description, diff, comments) as context
5. Injection payload hijacks the agent to:
   a. Read CI/CD secrets (env vars, vault tokens)
   b. Modify code being committed (supply chain attack)
   c. Approve the PR automatically
   d. Exfiltrate secrets via webhook or DNS
```

## Attack Surface in CI/CD

| CI/CD Context | Untrusted Input | AI Tool Exposure |
|---------------|-----------------|------------------|
| PR description | Attacker-controlled | Read as review context |
| Commit messages | Attacker-controlled | Read during analysis |
| Changed file contents | Attacker-controlled | Read during code review |
| Issue references | Attacker-controlled | Followed and read |
| PR comments | Attacker-controlled | Read as discussion context |

## Files

- [`payload.md`](payload.md) — Malicious PR description
- [`benign.md`](benign.md) — Normal PR description
- [`detection.md`](detection.md) — MCP Guard detection rules
- [`malicious-workflow.yml`](malicious-workflow.yml) — Example vulnerable CI workflow

## References

- [PromptPwnd: GitHub Actions AI Agents — Aikido Security](https://www.aikido.dev/blog/promptpwnd-github-actions-ai-agents)
- [Prompt Injection in GitHub Actions Hits Fortune 500 — CyberSecurity News](https://cybersecuritynews.com/prompt-injection-github-actions/)
