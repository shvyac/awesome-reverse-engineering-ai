# awesome-reverse-engineering-ai [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版 / Japanese](README.ja.md)

A curated list of **AI / LLM / MCP tools for reverse engineering**: agent platforms like REA (Reverse Engineer Anything), IDA Pro and Ghidra MCP servers, mobile RE skills, and the classic tools they build on.

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b). Pull requests welcome.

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

- [AIshihzong/awesome-reverse-engineer-anything](https://github.com/AIshihzong/awesome-reverse-engineer-anything) ![](https://shvyac.github.io/b/AIshihzong/awesome-reverse-engineer-anything.svg) - Case studies of what AI agents took apart and rebuilt, and which used REA.
- [morluto/awesome-reverse-engineering](https://github.com/morluto/awesome-reverse-engineering) ![](https://shvyac.github.io/b/morluto/awesome-reverse-engineering.svg) - Curated reverse-engineering tools and learning resources for binaries, apps, firmware, file formats and protocols.
- [zhuyansen/awesome-ai-reverse-engineering](https://github.com/zhuyansen/awesome-ai-reverse-engineering) ![](https://shvyac.github.io/b/zhuyansen/awesome-ai-reverse-engineering.svg) - AI reverse engineering tools for coding agents, each repo read and security-graded.

## All-in-one agent platforms

- [duty1g/x64dbg-mcp-server](https://github.com/duty1g/x64dbg-mcp-server) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/duty1g/x64dbg-mcp-server.svg) - Native MCP plugin for x64dbg (written in Zig) that lets AI assistants set breakpoints, step through code and read memory.
- [LING71671/open-reverselab](https://github.com/LING71671/open-reverselab) ![](https://shvyac.github.io/b/LING71671/open-reverselab.svg) - MCP platform bundling Ghidra, Frida, x64dbg and Rizin, with 100+ tools and a runnable knowledge base.
- [morluto/rea](https://github.com/morluto/rea) ![](https://shvyac.github.io/b/morluto/rea.svg) - REA: reverse engineer anything with agents, from app behavior down to native binaries.
- [sjkim1127/Reversecore_MCP](https://github.com/sjkim1127/Reversecore_MCP) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/sjkim1127/Reversecore_MCP.svg) - Security-first MCP server for agent-driven reverse engineering and malware analysis, built on Radare2, YARA, LIEF and Capstone.

## IDA Pro + MCP

- [blacktop/ida-mcp-rs](https://github.com/blacktop/ida-mcp-rs) ![](https://shvyac.github.io/b/blacktop/ida-mcp-rs.svg) - Headless IDA Pro MCP server written in Rust.
- [HexRaysSA/ida-mcp](https://github.com/HexRaysSA/ida-mcp) ![](https://shvyac.github.io/b/HexRaysSA/ida-mcp.svg) - Official IDA MCP server from Hex-Rays.
- [MeroZemory/ida-multi-mcp](https://github.com/MeroZemory/ida-multi-mcp) ![](https://shvyac.github.io/b/MeroZemory/ida-multi-mcp.svg) - Analyze multiple binaries at once through a single MCP endpoint.
- [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) ![](https://shvyac.github.io/b/mrexodia/ida-pro-mcp.svg) - The most widely used bridge between IDA Pro and language models via MCP.
- [P4nda0s/IDA-NO-MCP](https://github.com/P4nda0s/IDA-NO-MCP) ![](https://shvyac.github.io/b/P4nda0s/IDA-NO-MCP.svg) - A lighter, faster alternative to the usual IDA MCP interaction mode.

## Ghidra + MCP / CLI

- [akiselev/ghidra-cli](https://github.com/akiselev/ghidra-cli) ![](https://shvyac.github.io/b/akiselev/ghidra-cli.svg) - Headless Ghidra analysis and decompilation from the command line, with JSON output for agents.
- [bethington/ghidra-mcp](https://github.com/bethington/ghidra-mcp) ![](https://shvyac.github.io/b/bethington/ghidra-mcp.svg) - Ghidra MCP server with 200+ tools: GUI plugin plus headless server, batch operations and Docker deployment.
- [clearbluejar/pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp) ![](https://shvyac.github.io/b/clearbluejar/pyghidra-mcp.svg) - Command-line Ghidra MCP server written in Python (PyGhidra).
- [cyberkaida/reverse-engineering-assistant](https://github.com/cyberkaida/reverse-engineering-assistant) ![](https://shvyac.github.io/b/cyberkaida/reverse-engineering-assistant.svg) - ReVa: MCP server for reverse engineering tasks in Ghidra.
- [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) ![](https://shvyac.github.io/b/LaurieWired/GhidraMCP.svg) - Popular Ghidra plugin that exposes an open program to LLM clients via MCP.
- [mrphrazer/ghidra-headless-mcp](https://github.com/mrphrazer/ghidra-headless-mcp) ![](https://shvyac.github.io/b/mrphrazer/ghidra-headless-mcp.svg) - Headless Ghidra MCP server for deep agent-driven analysis.

## Mobile / Android

- [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) ![](https://shvyac.github.io/b/iBotPeaches/Apktool.svg) - Classic tool for reverse engineering Android APK files.
- [index-login/MobileRE-Skill](https://github.com/index-login/MobileRE-Skill) ![](https://shvyac.github.io/b/index-login/MobileRE-Skill.svg) - Agent skill set for mobile RE: Frida hooks, unpacking, DEX dumps, Ghidra MCP.
- [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) ![](https://shvyac.github.io/b/zinja-coder/jadx-ai-mcp.svg) - JADX plugin that adds an MCP server for LLM-assisted Android APK analysis.

## Skills for coding agents

- [EncidXVII/claude-reverse-engineering-skill](https://github.com/EncidXVII/claude-reverse-engineering-skill) ![](https://shvyac.github.io/b/EncidXVII/claude-reverse-engineering-skill.svg) - General reverse engineering skill for Claude Code and other AI coding agents.

## Classic RE tools (building blocks)

Many AI agents above wrap these.

- [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) ![](https://shvyac.github.io/b/NationalSecurityAgency/ghidra.svg) - NSA's software reverse engineering framework.
- [radareorg/radare2](https://github.com/radareorg/radare2) ![](https://shvyac.github.io/b/radareorg/radare2.svg) - UNIX-like reverse engineering framework and command-line toolset.
- [rizinorg/cutter](https://github.com/rizinorg/cutter) ![](https://shvyac.github.io/b/rizinorg/cutter.svg) - GUI reverse engineering platform powered by Rizin.
- [WerWolv/ImHex](https://github.com/WerWolv/ImHex) ![](https://shvyac.github.io/b/WerWolv/ImHex.svg) - Hex editor with a pattern language, built for reverse engineers.
- [x64dbg/x64dbg](https://github.com/x64dbg/x64dbg) ![](https://shvyac.github.io/b/x64dbg/x64dbg.svg) - Open-source Windows debugger for malware analysis and RE.

## Contributing

Add entries via pull request: one line per tool, alphabetical within a section, with a short factual description. Cracks, license/DRM bypass tools, and malware will not be accepted.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
