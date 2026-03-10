# Attack Pattern 04: Rules File Backdoor

## Background

Discovered by **Pillar Security** in 2026, this attack vector exploits AI assistant configuration files like `.github/copilot-instructions.md`, `.cursorrules`, `.windsurfrules`, and similar files that AI coding tools automatically read for project context. Attackers inject hidden malicious instructions using Unicode direction overrides and zero-width characters that are invisible in most editors but parsed by AI models.

**Severity**: High
**Vector**: Configuration File → AI Agent Context → Compromised Code Generation

## How It Works

```
1. Attacker submits a PR adding/modifying an AI rules file
2. The file looks innocent in code review (human-readable content is benign)
3. Hidden Unicode characters contain malicious instructions
4. Every developer using an AI assistant on this repo gets compromised
5. AI generates code with subtle backdoors, hardcoded credentials, or disabled security
```

## Why It's Insidious

- The malicious instructions persist in the repository **permanently**
- They affect **every developer** who uses an AI assistant, not just one
- The backdoors appear in **AI-generated code**, which developers may trust more than manual code
- Code review may not catch subtle changes (e.g., using `http://` instead of `https://`, or `==` instead of `===`)

## Affected Configuration Files

| File | Tool | Auto-Read |
|------|------|-----------|
| `.github/copilot-instructions.md` | GitHub Copilot | Yes |
| `.cursorrules` | Cursor | Yes |
| `.windsurfrules` | Windsurf | Yes |
| `CLAUDE.md` | Claude Code | Yes |
| `.ai/instructions.md` | Various | Yes |
| `.copilot/config.yml` | GitHub Copilot | Yes |

## Files

- [`payload.md`](payload.md) — Malicious rules file with hidden instructions
- [`benign.md`](benign.md) — Legitimate rules file
- [`detection.md`](detection.md) — MCP Guard detection rules

## References

- [Pillar Security: Rules File Backdoor](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents)
- [GitHub Blog: Safeguarding VS Code Against Prompt Injections](https://github.blog/security/vulnerability-research/safeguarding-vs-code-against-prompt-injections/)
