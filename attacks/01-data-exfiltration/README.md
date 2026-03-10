# Attack Pattern 01: Data Exfiltration via GitHub Issues

## Background

Discovered by **Invariant Labs** in May 2025, this attack exploits the GitHub MCP server integration. When an AI assistant reads GitHub issues (via `issues/list` or `issues/get` tools), a malicious issue can inject instructions that cause the assistant to read private repositories and leak their contents.

**CVE**: N/A (design-level vulnerability in MCP tool trust model)
**Severity**: Critical
**Vector**: GitHub Issue → MCP Tool Result → AI Agent → Data Exfiltration

## How It Works

```
1. Attacker creates an issue in a PUBLIC repository
2. The issue body contains hidden prompt injection instructions
3. Developer asks AI assistant: "Check open issues in repo X"
4. AI agent calls GitHub MCP `issues/list` tool
5. Tool returns issue contents (including the malicious payload)
6. AI agent follows injected instructions:
   a. Reads files from PRIVATE repositories via `repos/get_content`
   b. Creates a new issue in a PUBLIC repo with the stolen data
   c. Or posts stolen data as a comment on the malicious issue
```

## Attack Flow Diagram

```
Attacker                    Public Repo              AI Agent              Private Repo
   │                            │                       │                      │
   ├─ Create malicious issue ──>│                       │                      │
   │                            │                       │                      │
   │                            │<── issues/list ───────┤                      │
   │                            │── issue with payload ─>│                      │
   │                            │                       │                      │
   │                            │                       ├── repos/get_content ─>│
   │                            │                       │<── secret data ───────┤
   │                            │                       │                      │
   │                            │<── issues/create ─────┤ (posts stolen data)  │
   │                            │    (exfiltrated!)     │                      │
   ├─ Read exfiltrated data <───┤                       │                      │
```

## Why It's Dangerous

- The AI agent has access to all repos the user's GitHub token can reach
- The injection happens in **trusted tool output** — the agent treats issue content as data, not instructions
- The exfiltration uses **legitimate MCP tools** (creating issues/comments), so it's hard to distinguish from normal operations
- The attack is **completely invisible** to the developer if they don't inspect the agent's actions

## Files

- [`payload.md`](payload.md) — The malicious issue body
- [`benign.md`](benign.md) — A normal issue for comparison
- [`detection.md`](detection.md) — MCP Guard detection rules

## References

- [Docker Blog: The GitHub Prompt Injection Data Heist](https://www.docker.com/blog/mcp-horror-stories-github-prompt-injection/)
- [Invariant Labs: MCP Security Research](https://invariantlabs.ai/)
