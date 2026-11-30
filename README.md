# awesome-reverse-engineering-ai [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版 / Japanese](README.ja.md)

A curated list of **AI / LLM / MCP tools for reverse engineering**: agent platforms like REA (Reverse Engineer Anything), IDA Pro and Ghidra MCP servers, mobile RE skills, and the classic tools they build on.

⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io). Pull requests welcome.

> **Ethics & legality**: Use these resources only for lawful, authorized purposes (security research, interoperability, education, malware defense). Respect software licenses and EULAs, and local law (e.g. Japan's Unauthorized Computer Access Law and Unfair Competition Prevention Act). Do not use them to crack software, bypass DRM or license checks, or build malware.

## Contents

- [Related awesome lists](#related-awesome-lists)
- [All-in-one agent platforms](#all-in-one-agent-platforms)
- [IDA Pro + MCP](#ida-pro--mcp)
- [Ghidra + MCP / CLI](#ghidra--mcp--cli)
- [Mobile / Android](#mobile--android)
- [Skills for coding agents](#skills-for-coding-agents)
- [Classic RE tools (building blocks)](#classic-re-tools-building-blocks)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Related awesome lists

- [AIshihzong/awesome-reverse-engineer-anything](https://github.com/AIshihzong/awesome-reverse-engineer-anything) ![GitHub stars](https://img.shields.io/github/stars/AIshihzong/awesome-reverse-engineer-anything?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/AIshihzong/awesome-reverse-engineer-anything?style=flat) - Case studies of what AI agents took apart and rebuilt, and which used REA.
- [morluto/awesome-reverse-engineering](https://github.com/morluto/awesome-reverse-engineering) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/morluto/awesome-reverse-engineering?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/morluto/awesome-reverse-engineering?style=flat) - Curated reverse-engineering tools and learning resources for binaries, apps, firmware, file formats and protocols.
- [zhuyansen/awesome-ai-reverse-engineering](https://github.com/zhuyansen/awesome-ai-reverse-engineering) ![GitHub stars](https://img.shields.io/github/stars/zhuyansen/awesome-ai-reverse-engineering?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/zhuyansen/awesome-ai-reverse-engineering?style=flat) - AI reverse engineering tools for coding agents, each repo read and security-graded.

## All-in-one agent platforms

- [LING71671/open-reverselab](https://github.com/LING71671/open-reverselab) ![GitHub stars](https://img.shields.io/github/stars/LING71671/open-reverselab?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LING71671/open-reverselab?style=flat) - MCP platform bundling Ghidra, Frida, x64dbg and Rizin, with 100+ tools and a runnable knowledge base.
- [morluto/rea](https://github.com/morluto/rea) ![GitHub stars](https://img.shields.io/github/stars/morluto/rea?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/morluto/rea?style=flat) - REA: reverse engineer anything with agents, from app behavior down to native binaries.

## IDA Pro + MCP

- [blacktop/ida-mcp-rs](https://github.com/blacktop/ida-mcp-rs) ![GitHub stars](https://img.shields.io/github/stars/blacktop/ida-mcp-rs?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/blacktop/ida-mcp-rs?style=flat) - Headless IDA Pro MCP server written in Rust.
- [HexRaysSA/ida-mcp](https://github.com/HexRaysSA/ida-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/HexRaysSA/ida-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/HexRaysSA/ida-mcp?style=flat) - Official IDA MCP server from Hex-Rays.
- [MeroZemory/ida-multi-mcp](https://github.com/MeroZemory/ida-multi-mcp) ![GitHub stars](https://img.shields.io/github/stars/MeroZemory/ida-multi-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/MeroZemory/ida-multi-mcp?style=flat) - Analyze multiple binaries at once through a single MCP endpoint.
- [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) ![GitHub stars](https://img.shields.io/github/stars/mrexodia/ida-pro-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F10%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mrexodia/ida-pro-mcp?style=flat) - The most widely used bridge between IDA Pro and language models via MCP.
- [P4nda0s/IDA-NO-MCP](https://github.com/P4nda0s/IDA-NO-MCP) ![GitHub stars](https://img.shields.io/github/stars/P4nda0s/IDA-NO-MCP?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/P4nda0s/IDA-NO-MCP?style=flat) - A lighter, faster alternative to the usual IDA MCP interaction mode.

## Ghidra + MCP / CLI

- [akiselev/ghidra-cli](https://github.com/akiselev/ghidra-cli) ![GitHub stars](https://img.shields.io/github/stars/akiselev/ghidra-cli?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/akiselev/ghidra-cli?style=flat) - Headless Ghidra analysis and decompilation from the command line, with JSON output for agents.
- [bethington/ghidra-mcp](https://github.com/bethington/ghidra-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/bethington/ghidra-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bethington/ghidra-mcp?style=flat) - Ghidra MCP server with 200+ tools: GUI plugin plus headless server, batch operations and Docker deployment.
- [clearbluejar/pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/clearbluejar/pyghidra-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/clearbluejar/pyghidra-mcp?style=flat) - Command-line Ghidra MCP server written in Python (PyGhidra).
- [cyberkaida/reverse-engineering-assistant](https://github.com/cyberkaida/reverse-engineering-assistant) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/cyberkaida/reverse-engineering-assistant?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/cyberkaida/reverse-engineering-assistant?style=flat) - ReVa: MCP server for reverse engineering tasks in Ghidra.
- [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/LaurieWired/GhidraMCP?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F10-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LaurieWired/GhidraMCP?style=flat) - Popular Ghidra plugin that exposes an open program to LLM clients via MCP.
- [mrphrazer/ghidra-headless-mcp](https://github.com/mrphrazer/ghidra-headless-mcp) ![GitHub stars](https://img.shields.io/github/stars/mrphrazer/ghidra-headless-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mrphrazer/ghidra-headless-mcp?style=flat) - Headless Ghidra MCP server for deep agent-driven analysis.

## Mobile / Android

- [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) ![GitHub stars](https://img.shields.io/github/stars/iBotPeaches/Apktool?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/iBotPeaches/Apktool?style=flat) - Classic tool for reverse engineering Android APK files.
- [index-login/MobileRE-Skill](https://github.com/index-login/MobileRE-Skill) ![GitHub stars](https://img.shields.io/github/stars/index-login/MobileRE-Skill?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/index-login/MobileRE-Skill?style=flat) - Agent skill set for mobile RE: Frida hooks, unpacking, DEX dumps, Ghidra MCP.
- [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/zinja-coder/jadx-ai-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/zinja-coder/jadx-ai-mcp?style=flat) - JADX plugin that adds an MCP server for LLM-assisted Android APK analysis.

## Skills for coding agents

- [EncidXVII/claude-reverse-engineering-skill](https://github.com/EncidXVII/claude-reverse-engineering-skill) ![GitHub stars](https://img.shields.io/github/stars/EncidXVII/claude-reverse-engineering-skill?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/EncidXVII/claude-reverse-engineering-skill?style=flat) - General reverse engineering skill for Claude Code and other AI coding agents.

## Classic RE tools (building blocks)

Many AI agents above wrap these.

- [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) ![GitHub stars](https://img.shields.io/github/stars/NationalSecurityAgency/ghidra?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NationalSecurityAgency/ghidra?style=flat) - NSA's software reverse engineering framework.
- [radareorg/radare2](https://github.com/radareorg/radare2) ![GitHub stars](https://img.shields.io/github/stars/radareorg/radare2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/radareorg/radare2?style=flat) - UNIX-like reverse engineering framework and command-line toolset.
- [rizinorg/cutter](https://github.com/rizinorg/cutter) ![GitHub stars](https://img.shields.io/github/stars/rizinorg/cutter?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rizinorg/cutter?style=flat) - GUI reverse engineering platform powered by Rizin.
- [WerWolv/ImHex](https://github.com/WerWolv/ImHex) ![GitHub stars](https://img.shields.io/github/stars/WerWolv/ImHex?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F12%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/WerWolv/ImHex?style=flat) - Hex editor with a pattern language, built for reverse engineers.
- [x64dbg/x64dbg](https://github.com/x64dbg/x64dbg) ![GitHub stars](https://img.shields.io/github/stars/x64dbg/x64dbg?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/x64dbg/x64dbg?style=flat) - Open-source Windows debugger for malware analysis and RE.

## Contributing

Add entries via pull request: one line per tool, alphabetical within a section, with a short factual description. Cracks, license/DRM bypass tools, and malware will not be accepted.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
