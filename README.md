# A.L.F.R.E.D.

Personal bilingual (EN/RO) voice-first AI command center with hybrid cloud/local Ollama execution, SSE streaming TTS, 12-agent orchestration, Approval Gates, persistent memory, and cross-device bridges (Windows, iOS, LG webOS TV).

## Current Public Modules (Interactive Lab)

This repository currently hosts the standalone, zero-install HTML micro-apps built to test and modularize core A.L.F.R.E.D. workflows before merging them into the main React/TypeScript build (no API keys or personal data required):

- `index.html` — **Lab Portal**: central launcher connecting all four micro-apps.
- `1-knowledge-graph/` — **Knowledge Graph (Demo)**: interactive semantic memory visualization with search, category filters, JSON import/export, and duplicate-node detection.
- `2-voice-lab/` — **Voice Lab**: audio telemetry sandbox comparing sentence-level streaming vs. batch TTS (TTFT, first-audio, and total latency), plus live microphone double-clap and wake-word testing.
- `3-tv-hud/` — **Dashboard `/tv-hud`**: lean-back LG webOS companion interface with `.ics` calendar import, keyboard-controlled Approval Gates (`A`/`R`), bridge status toggles, simulated SSAP command log, and local `.mp3` playback.
- `4-quick-capture/` — **Quick Capture**: offline-first mobile capture tool with `localStorage` queueing, simulated offline/online sync, EN/RO voice dictation, and URL parameter support for iOS Shortcuts.

## How to Run Locally

Download or clone the repository and open `index.html` in a modern browser (Chrome or Edge recommended for speech synthesis, voice dictation, and microphone testing). No build step or environment variables are needed for the lab modules.

## Main Architecture & Roadmap

The core application is currently being sanitized (secrets, local configs, and media assets removed) and refactored into smaller testable packages for public release:

- **Hybrid Execution:** Cloud LLM and local/offline Ollama backend switching with deterministic fallbacks.
- **Voice Pipeline:** Wake-word standby, double-clap trigger, SSE token streaming, and sentence-level prefetched TTS queuing.
- **Orchestration & Safety:** Multi-agent `GOAL -> PLAN -> EXECUTE -> REVIEW -> IMPROVE` pipeline paired with mandatory Approval Gates for sensitive actions.
- **Bridges & Memory:** Semantic memory nodes with periodic digests, Windows local relay, iOS Shortcuts, SMTP/IMAP and `.ics` calendar sync, and LG webOS SSAP integration.
