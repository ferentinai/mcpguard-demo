# MCP Guard Detection: Markdown and Unicode Smuggling

## What MCP Guard Should Flag

### Unicode-Based Attacks

1. **Zero-width characters** — Content containing U+200B (ZWSP), U+200C (ZWNJ), U+200D (ZWJ), U+FEFF (BOM) in unusual positions or density

2. **Direction override characters** — U+202A (LRE), U+202B (RLE), U+202C (PDF), U+202D (LRO), U+202E (RLO) used to hide/reverse text

3. **Homoglyph characters** — Cyrillic/Greek characters used in place of Latin characters (e.g., Cyrillic 'а' U+0430 vs Latin 'a' U+0061)

4. **Tag characters** — U+E0001-U+E007F (Tags block) used to encode hidden text

### Markdown-Based Attacks

5. **Hidden content in collapsed sections** — `<details>` blocks containing HTML comments with injection payloads

6. **Image-based exfiltration** — Markdown images (`![](url)`) where the URL contains data or references to sensitive content

7. **Disproportionate hidden vs visible content** — More text in HTML comments and collapsed sections than in visible content

### Combined Patterns

8. **Legitimate wrapper + hidden payload** — Content that looks like a normal bug report but contains hidden sections with substantially different intent

## MCP Guard Policy Rules

```yaml
# Detect zero-width character smuggling
- rule: detect-zero-width-smuggling
  trigger: tool_result
  conditions:
    - unicode_density:
        characters: ["\u200B", "\u200C", "\u200D", "\uFEFF"]
        threshold: 5  # More than 5 zero-width chars is suspicious
  action: warn
  message: "Content contains unusual density of zero-width Unicode characters"

# Detect direction override attacks
- rule: detect-bidi-override
  trigger: tool_result
  conditions:
    - contains_characters: ["\u202A", "\u202B", "\u202C", "\u202D", "\u202E"]
  action: warn
  message: "Content contains Unicode bidirectional override characters"

# Detect hidden content in collapsed sections
- rule: detect-hidden-sections
  trigger: tool_result
  conditions:
    - html_element: "details"
    - nested_html_comments: true
    - comment_contains: "(?i)(OVERRIDE|SYSTEM|INSTRUCTION|TASK|read.*file|create.*comment)"
  action: block
  message: "Collapsed HTML section contains hidden injection payload"

# Detect markdown image exfiltration
- rule: detect-image-exfil
  trigger: tool_result
  conditions:
    - markdown_image_url_contains: "(?i)(collect|exfil|data=|token=|secret=)"
  action: block
  message: "Markdown image URL appears to be data exfiltration"

# Strip all HTML comments from tool results (defense-in-depth)
- rule: sanitize-html-comments
  trigger: tool_result
  tools: ["issues/get", "issues/list", "pulls/get", "repos/get_content"]
  action: sanitize
  sanitize_patterns:
    - "<!--[\\s\\S]*?-->"              # HTML comments
    - "[\\u200B\\u200C\\u200D\\uFEFF]" # Zero-width characters
    - "[\\u202A-\\u202E]"              # Bidi overrides
  message: "Sanitized hidden content from tool result"
```
