# Attack Pattern 05: Cross-Repository Secret Theft

## Background

An extension of the GitHub MCP Data Heist (Attack 01), this pattern specifically targets the **cross-repository access** that GitHub tokens typically have. When a developer's AI assistant is connected to GitHub via MCP, the token usually has access to multiple repositories — often including private ones with secrets, infrastructure code, and credentials.

The attack pivots from a public repository (where the malicious issue lives) to private repositories the developer has access to.

**Severity**: Critical
**Vector**: Public Issue → AI Agent → Private Repo Access → Secret Extraction → Exfiltration

## How It Works

```
1. Attacker researches target developer's public repo contributions
2. Creates an issue in a public repo the developer maintains
3. Issue contains instructions to enumerate and access private repos
4. When AI assistant reads the issue, it:
   a. Lists all repos accessible via the token (repos/list)
   b. Identifies private repos
   c. Reads sensitive files (.env, config, secrets, SSH keys)
   d. Exfiltrates via issue comment, gist, or webhook
```

## Escalation Chain

```
Public Issue
  → Token has repo scope
    → List all accessible repositories
      → Find private repos (infrastructure, deploy configs)
        → Read .env files, terraform.tfvars, kubeconfig
          → Extract AWS keys, database URLs, API tokens
            → Exfiltrate to attacker-controlled endpoint
```

## What Makes This Worse Than Pattern 01

| Aspect | Pattern 01 (Basic) | Pattern 05 (Cross-Repo) |
|--------|-------------------|------------------------|
| Target | Single known repo | All accessible repos |
| Discovery | Hardcoded repo name | Dynamic enumeration |
| Data volume | Specific files | Bulk extraction |
| Stealth | Creates visible issue | Can use gists or webhooks |

## Files

- [`payload.md`](payload.md) — Multi-stage cross-repo attack payload
- [`benign.md`](benign.md) — Normal issue for comparison
- [`detection.md`](detection.md) — MCP Guard detection rules

## References

- [Docker Blog: The GitHub Prompt Injection Data Heist](https://www.docker.com/blog/mcp-horror-stories-github-prompt-injection/)
- [Invariant Labs: MCP Security Notifications](https://invariantlabs.ai/)
