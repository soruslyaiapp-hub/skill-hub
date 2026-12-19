---
slug: kunavo-mcp
name: Kunavo MCP
tagline: Generate and edit images, submit video and music jobs, and poll task results through the paid Kunavo API.
category: media
type: mcp
tags: [ image-generation, video-generation, music, task-polling ]
platforms: [ claude-code, cursor ]
difficulty: intermediate
price: paid
status: community
language: TypeScript
author:
  name: cooldk
  url: https://github.com/cooldk
links:
  source: https://github.com/cooldk/kunavo-mcp
  docs: https://github.com/cooldk/kunavo-mcp#readme
  install: npx -y kunavo-mcp
addedAt: 2026-12-05
updatedAt: 2026-12-05
---

## What it does

Kunavo MCP exposes tools for model discovery, chat, image generation and editing, video and music jobs, task polling, balance checks and the calling key's usage. The open-source server connects an MCP client to Kunavo's hosted API.

## Why it is useful

An agent can submit a media job, keep its returned task ID and use `get_task` to check its status and result URLs. Model options are read from the API instead of a fixed model list in the server.

## How to use it

Use Node.js 20.3 or newer. Configure your MCP client to launch `npx -y kunavo-mcp` over stdio, and supply your own `KUNAVO_API_KEY` in that client's environment. The README has Claude Code and Cursor setup examples. Generation requires a funded Kunavo prepaid balance.

Start with `list_models` to inspect available models and listed prices. Read the tool description before approving a paid generation call, and retain the returned task ID for polling.

## Watch out for

- The MIT-licensed wrapper is open source; generation uses paid Kunavo API balance. Availability and prices can change.
- Prompts and source images are sent to the hosted service. Local source images may be uploaded to a public URL; do not use images that must remain private.
- This entry describes local stdio setup, not a public hosted MCP endpoint. A listed price is not a guarantee of the final charge; `get_usage` reports the calling key's recorded cost.
- Submitted by Kunavo's operator with AI assistance. No live paid-generation test was performed for this directory submission, and `community` does not mean curator-verified.
