---
slug: health-vietnam
name: Health Vietnam MCP & Skills
tagline: Zero-auth Remote MCP (12 tools), 60 clinical calculators, 52 health quizzes, 134,700+ Vietnam clinics, and 5 SKILL.md packs.
category: integrations
type: mcp
tags: [ mcp, healthcare, clinical-tools, medical-directory ]
platforms: [ claude-code, claude-ai, codex, cursor, vscode, any ]
difficulty: beginner
price: free
status: community
language: Multilingual
author:
  name: Health Vietnam
  url: https://github.com/healthvietnam
links:
  source: https://github.com/healthvietnam/healthvietnam.com
  docs: https://healthvietnam.com/mcp
  install: npx skills add healthvietnam/healthvietnam.com
addedAt: 2026-12-24
updatedAt: 2026-12-24
featured: false
---

## What it does

Health Vietnam (`v1.2.0`, `CC-BY-4.0`) provides a zero-auth, read-only Remote MCP server at `https://healthvietnam.com/mcp` exposing 12 structured tools alongside 5 installable `SKILL.md` clinical and wellness skills (`medical-qa-research`, `lab-result-interpreter`, `nutrition-and-diet-planner`, `maternal-and-family-wellness`, and `sea-multilingual-health-navigator`). Agents can query 60 peer-reviewed clinical calculators (60/60 reachable via MCP), 52 evidence-based health quiz methodologies across 28 specialties, 134,700+ Vietnam medical & BHYT facilities, and localized public methodology centers across a 15-language directory.

## Why it is useful

- Gives coding agents and MCP clients deterministic clinical formulas and public methodology dossiers rather than ungrounded prose estimates.
- Covers WHO Asia-Pacific and international thresholds (e.g., Asia-Pacific BMI, CKD-EPI 2021 eGFR, Sampson-NIH 2020 LDL, FIB-4) with zero API key setup.
- Enforces Zero-PHI statelessness across read-only MCP tool calls and provides localized guides in 8 Southeast Asian & international languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) within a 15-language web directory.

## How to use it

Install the five `SKILL.md` packages:

```bash
npx skills add healthvietnam/healthvietnam.com
```

Or connect any Streamable HTTP MCP client directly to the read-only endpoint:

```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

For raw HTTP or CLI verification (`tools/list`), pass a standard or custom `User-Agent` header (bare default scraper UAs like `curl/...` or `python-requests/*` are blocked by Cloudflare WAF):

```bash
curl -sS -A "HealthVietnam-MCP-Client/1.0" -H "Content-Type: application/json" \
  -X POST https://healthvietnam.com/mcp \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Watch out for

- **Educational reference only:** Not a medical device, diagnosis, or replacement for licensed clinical care.
- **Zero-PHI:** Never pass personally identifiable health data or patient records in prompts or tool calls.
- **HTTP User-Agent:** Automated scripts calling `https://healthvietnam.com/mcp` directly should set an explicit application `User-Agent` header.
