# Claim Check — Video & Podcast Fact-Checker

A browser-only fact-checking tool that transcribes uploaded audio/video clips using Pollinations Speech-to-Text, extracts factual claims with timestamps, verifies each claim with Exa Search MCP (`https://gen.pollinations.ai/mcp/exa`), and presents verdicts with validated source links.

Built for Pollinations Quest [#23942](https://github.com/pollinations/pollinations/issues/23942).

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## Live Demo
https://robloxscripter23.github.io/video-claim-checker/

## Features
- **Audio & Video Transcription**: Upload MP3/WAV/M4A/WebM/MP4 files directly to `/v1/audio/transcriptions` using `microsoft/mai-transcribe-2.5` or `openai/whisper-large-v3` (both quest-credit eligible).
- **Exa MCP Web Search**: Calls `web_search_exa` ($0.007/search, quest credit) and parses both JSON-RPC and SSE responses.
- **Structured Verdicts & Summary Counts**: `SUPPORTED`, `REFUTED`, `MISLEADING`, `UNVERIFIED` with clickable, protocol-validated source links and Markdown export.
- **Pollinations Pay (`<polli-connect>`)**: Users sign in and pay from their own balance. Default model: `openai/gpt-5.4-nano` (quest credit).
- **XSS-Safe**: All model output and URLs are rendered safely via DOM APIs (`textContent` + URL protocol checks).
