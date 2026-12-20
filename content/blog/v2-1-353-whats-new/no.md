---
title: "Nytt i Claude Code v2.1.353"
description: "Skills fra MCP-tjenere er nå generelt tilgjengelige. La til `earlier_results` til `claude -p --output-format json` for å vise svar fra tidligere sving når…"
pubDate: "2026-12-20T11:39:52.856Z"
author: "Claude Code Learn"
tags:
  - "changelog"
  - "release"
sources:
      - "https://code.claude.com/docs/en/claude_code_docs_map.md"
draft: false
---

Skills fra MCP-tjenere er nå generelt tilgjengelige. La til `earlier_results` til `claude -p --output-format json` for å vise svar fra tidligere sving når bakgrunnsarbeid starter et nytt sving. La til `{ asApp: true }`-alternativ til `$.mcp.call` i mods for å kalle app-only MCP-verktøy. Fikset ulike problemer med MCP-verktøykall og HTTP-servertilkoblingsproblemer.

**Kilder:**
- https://code.claude.com/docs/en/claude_code_docs_map.md
