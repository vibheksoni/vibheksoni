# Vibhek Soni

Backend engineer in New York building API infrastructure and security tools. Open to backend, AI infrastructure and security roles.

[vibheksoni.com](https://vibheksoni.com/) · [vibheksoni@engineer.com](mailto:vibheksoni@engineer.com) · [LinkedIn](https://www.linkedin.com/in/vibheksoni/)

## FreeTheAI

[FreeTheAI](https://freetheai.org/) is a free AI API and model marketplace behind one OpenAI-compatible endpoint. It has served over 248 billion tokens across 8.3 million requests ([stats](https://freetheai.org/stats)). Over 21,000 people are in its [Discord](https://discord.gg/secrets). I built and run the Go gateway, including its accounts, billing, rate limits and abuse controls. [Docs](https://freetheai.org/docs) · [Status](https://freetheai.org/status)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/freetheai-request-dark.png">
  <img src="assets/freetheai-request-light.png" width="100%" alt="How a request moves through FreeTheAI at api.freetheai.org/v1: clients such as OpenAI SDKs, Claude Code and agents call the gateway, which handles keys, credits, rate limits and abuse checks. The router picks the model by price or speed and sends the request to the free model pool or marketplace sellers. The gateway keeps accounts and the ledger in PostgreSQL and limits and request state in Redis.">
</picture>

## stealth-browser-mcp

[stealth-browser-mcp](https://github.com/vibheksoni/stealth-browser-mcp) lets AI agents drive a real Chrome browser over MCP. They can navigate, hook network requests, pull out page elements and clone a UI. It is written in Python and has over 3,400 stars, with code merged from ten outside contributors. I wrote up [how I built it](https://opendoors.wtf/blog/stealth-browser-mcp/).

## Other work

- [GoonPAI](https://goonpai.chat/) · roleplay chat site on the FreeTheAI API · Go, Nuxt
- [secrets.wtf](https://secrets.wtf/) · 181 exposed Ollama and LM Studio servers and how to fix them
- [UniClaudeProxy](https://github.com/vibheksoni/UniClaudeProxy) · Claude Code on OpenAI, Gemini, DeepSeek and Ollama
- [UniSessions](https://github.com/vibheksoni/session-export) · moves chat sessions between Claude Code, Codex and other coding agents
- [unbuned](https://github.com/vibheksoni/unbuned) · pulls the JavaScript back out of Bun executables
- [t3router](https://github.com/vibheksoni/t3router) · t3.chat models from the terminal · Rust

<details>
<summary>More</summary>

- [axiomtrade-rs](https://github.com/vibheksoni/axiomtrade-rs) · async trading API SDK · Rust
- [VerbalCodeAI](https://github.com/vibheksoni/VerbalCodeAi) · local code search · Python
- [quickcontext](https://github.com/vibheksoni/quickcontext) · code context engine · Rust, Python
- [pypi-query-mcp-server](https://github.com/vibheksoni/pypi-query-mcp-server) · PyPI lookups over MCP · Python
- [crawl](https://github.com/vibheksoni/crawl) · web search, fetch and screenshots · Python
- [Stock Assist](https://github.com/vibheksoni/stock-assist) · AI stock research app, 46 users · Flask
- [reversing-utils](https://github.com/vibheksoni/reversing-utils) · reverse engineering helpers
- [dma-spoofer](https://github.com/vibheksoni/dma-spoofer) · Windows hardware ID research · Rust

</details>

## Writing

I write up what I find on [OpenDoors](https://opendoors.wtf/).

- [Keeping a free AI API fair at 246 billion tokens](https://opendoors.wtf/blog/keeping-a-free-ai-api-fair/)
- [Taking apart Bun executables with unbuned](https://opendoors.wtf/blog/unbuned-bun-executables/)

## About

**Stack** · Go, Python, Rust, C, PostgreSQL, Redis, FastAPI, Gin, Docker, Linux<br>
**Security** · reverse engineering, protocol analysis, network scanning<br>
**Education** · B.S. Computer Science, WGU, 2026 · [ITIL 4](https://badges.peoplecert.org/Badge/en/2/3CCF0E54-7F7F-40A5-A9AC-BF1FB204B1AA) · [Linux Essentials](https://www.credly.com/badges/60d6cd3d-fbda-4552-8f37-b6ea79a85471) · [Cisco Cybersecurity](https://www.credly.com/badges/6b8b3185-bd04-405e-92ca-134c70312e95)

[FreeTheAI](https://freetheai.org/) · [secrets.wtf](https://secrets.wtf/) · [OpenDoors](https://opendoors.wtf/) · [X](https://x.com/ImVibhek) · [YouTube](https://www.youtube.com/@vibheksoni) · [Instagram](https://www.instagram.com/nyc.vibhek/) · [Buy Me a Coffee](https://buymeacoffee.com/vibheksoni)
