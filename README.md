# Claim Check

A browser-only tool that extracts factual claims from video or podcast transcripts, optionally verifies them with Exa Search via Pollinations MCP (`https://gen.pollinations.ai/mcp/exa`), and displays verdicts with sources.

Built for Pollinations Quest [#23942](https://github.com/pollinations/pollinations/issues/23942).

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## Features
- Extracts up to 5 checkable claims with timestamps preserved.
- Optional Exa Search MCP verification (`web_search_exa`, $0.007/search on quest credit).
- Verdicts: `SUPPORTED`, `REFUTED`, `MISLEADING`, `UNVERIFIED` with cited URLs.
- Pollinations Pay (`<polli-connect>`) — users sign in and spend their own balance.
