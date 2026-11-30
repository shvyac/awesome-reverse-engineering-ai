# awesome-reverse-engineering-ai [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md)

**リバースエンジニアリング向けのAI / LLM / MCPツール**を集めたリストです。REA(Reverse Engineer Anything)のようなエージェント基盤、IDA Pro / Ghidra の MCP サーバー、モバイル向けREスキル、それらの土台になる定番ツールを掲載しています。

⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。プルリクエスト歓迎です。

> **倫理と法令遵守**: 合法かつ許可された目的(セキュリティ研究、相互運用性の確保、教育、マルウェア対策)でのみ利用してください。ソフトウェアのライセンス・EULA、各国の法令(日本では不正アクセス禁止法、不正競争防止法など)を守ってください。クラック、DRM・ライセンス認証の回避、マルウェア作成には使用しないでください。

## 目次

- [関連するawesomeリスト](#関連するawesomeリスト)
- [オールインワン型エージェント基盤](#オールインワン型エージェント基盤)
- [IDA Pro + MCP](#ida-pro--mcp)
- [Ghidra + MCP / CLI](#ghidra--mcp--cli)
- [モバイル / Android](#モバイル--android)
- [コーディングエージェント向けスキル](#コーディングエージェント向けスキル)
- [定番REツール(土台)](#定番reツール土台)
- [コントリビュート](#コントリビュート)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## 関連するawesomeリスト

- [AIshihzong/awesome-reverse-engineer-anything](https://github.com/AIshihzong/awesome-reverse-engineer-anything) ![GitHub stars](https://img.shields.io/github/stars/AIshihzong/awesome-reverse-engineer-anything?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/AIshihzong/awesome-reverse-engineer-anything?style=flat) - AIエージェントが分解・再構築した事例集と、REAを実際に使った事例。
- [morluto/awesome-reverse-engineering](https://github.com/morluto/awesome-reverse-engineering) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/morluto/awesome-reverse-engineering?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/morluto/awesome-reverse-engineering?style=flat) - バイナリ・アプリ・ファームウェア・ファイル形式・プロトコル向けのリバースエンジニアリングツールと学習リソース集。
- [zhuyansen/awesome-ai-reverse-engineering](https://github.com/zhuyansen/awesome-ai-reverse-engineering) ![GitHub stars](https://img.shields.io/github/stars/zhuyansen/awesome-ai-reverse-engineering?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/zhuyansen/awesome-ai-reverse-engineering?style=flat) - コーディングエージェント向けのAI REツール集。各リポジトリを確認し、安全性を評価しています。

## オールインワン型エージェント基盤

- [LING71671/open-reverselab](https://github.com/LING71671/open-reverselab) ![GitHub stars](https://img.shields.io/github/stars/LING71671/open-reverselab?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LING71671/open-reverselab?style=flat) - Ghidra・Frida・x64dbg・Rizin をまとめたMCP基盤。100以上のツールと実行可能な知識ベース付き。
- [morluto/rea](https://github.com/morluto/rea) ![GitHub stars](https://img.shields.io/github/stars/morluto/rea?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/morluto/rea?style=flat) - REA。エージェントでアプリの挙動からネイティブバイナリまで何でもリバースエンジニアリングする。

## IDA Pro + MCP

- [blacktop/ida-mcp-rs](https://github.com/blacktop/ida-mcp-rs) ![GitHub stars](https://img.shields.io/github/stars/blacktop/ida-mcp-rs?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/blacktop/ida-mcp-rs?style=flat) - Rust製のヘッドレスIDA Pro MCPサーバー。
- [HexRaysSA/ida-mcp](https://github.com/HexRaysSA/ida-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/HexRaysSA/ida-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/HexRaysSA/ida-mcp?style=flat) - Hex-Rays 公式の IDA MCP サーバー。
- [MeroZemory/ida-multi-mcp](https://github.com/MeroZemory/ida-multi-mcp) ![GitHub stars](https://img.shields.io/github/stars/MeroZemory/ida-multi-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/MeroZemory/ida-multi-mcp?style=flat) - 1つのMCPエンドポイントで複数バイナリを同時に解析。
- [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) ![GitHub stars](https://img.shields.io/github/stars/mrexodia/ida-pro-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F10%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mrexodia/ida-pro-mcp?style=flat) - IDA Pro と言語モデルをMCPでつなぐ、最も広く使われているブリッジ。
- [P4nda0s/IDA-NO-MCP](https://github.com/P4nda0s/IDA-NO-MCP) ![GitHub stars](https://img.shields.io/github/stars/P4nda0s/IDA-NO-MCP?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/P4nda0s/IDA-NO-MCP?style=flat) - 一般的なIDA MCPより軽く高速な代替手段。

## Ghidra + MCP / CLI

- [akiselev/ghidra-cli](https://github.com/akiselev/ghidra-cli) ![GitHub stars](https://img.shields.io/github/stars/akiselev/ghidra-cli?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/akiselev/ghidra-cli?style=flat) - コマンドラインからヘッドレスで解析・逆コンパイルし、エージェント向けにJSON出力。
- [bethington/ghidra-mcp](https://github.com/bethington/ghidra-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/bethington/ghidra-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/bethington/ghidra-mcp?style=flat) - 200以上のツールを備えたGhidra MCPサーバー。GUIプラグインとヘッドレスサーバー、バッチ操作、Docker対応。
- [clearbluejar/pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/clearbluejar/pyghidra-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F02-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/clearbluejar/pyghidra-mcp?style=flat) - Python(PyGhidra)製のコマンドライン型Ghidra MCPサーバー。
- [cyberkaida/reverse-engineering-assistant](https://github.com/cyberkaida/reverse-engineering-assistant) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/cyberkaida/reverse-engineering-assistant?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/cyberkaida/reverse-engineering-assistant?style=flat) - ReVa。Ghidraでのリバースエンジニアリング作業向けMCPサーバー。
- [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/LaurieWired/GhidraMCP?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F10-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LaurieWired/GhidraMCP?style=flat) - 開いているプログラムをMCP経由でLLMクライアントに公開する、人気のGhidraプラグイン。
- [mrphrazer/ghidra-headless-mcp](https://github.com/mrphrazer/ghidra-headless-mcp) ![GitHub stars](https://img.shields.io/github/stars/mrphrazer/ghidra-headless-mcp?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mrphrazer/ghidra-headless-mcp?style=flat) - エージェントによる深い解析のためのヘッドレスGhidra MCPサーバー。

## モバイル / Android

- [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) ![GitHub stars](https://img.shields.io/github/stars/iBotPeaches/Apktool?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F07%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/iBotPeaches/Apktool?style=flat) - Android APK のリバースエンジニアリングの定番ツール。
- [index-login/MobileRE-Skill](https://github.com/index-login/MobileRE-Skill) ![GitHub stars](https://img.shields.io/github/stars/index-login/MobileRE-Skill?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/index-login/MobileRE-Skill?style=flat) - モバイルRE向けのエージェントスキル集。Frida hook、脱殻、DEXダンプ、Ghidra MCP。
- [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/zinja-coder/jadx-ai-mcp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/zinja-coder/jadx-ai-mcp?style=flat) - JADXにMCPサーバーを組み込み、LLMによるAndroid APK解析を可能にするプラグイン。

## コーディングエージェント向けスキル

- [EncidXVII/claude-reverse-engineering-skill](https://github.com/EncidXVII/claude-reverse-engineering-skill) ![GitHub stars](https://img.shields.io/github/stars/EncidXVII/claude-reverse-engineering-skill?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/EncidXVII/claude-reverse-engineering-skill?style=flat) - Claude Code などのAIコーディングエージェント向けの汎用リバースエンジニアリングスキル。

## 定番REツール(土台)

上記のAIエージェントの多くが、これらをラップしています。

- [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) ![GitHub stars](https://img.shields.io/github/stars/NationalSecurityAgency/ghidra?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NationalSecurityAgency/ghidra?style=flat) - NSA製のソフトウェアリバースエンジニアリング基盤。
- [radareorg/radare2](https://github.com/radareorg/radare2) ![GitHub stars](https://img.shields.io/github/stars/radareorg/radare2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/radareorg/radare2?style=flat) - UNIX風のリバースエンジニアリング基盤とコマンドラインツール群。
- [rizinorg/cutter](https://github.com/rizinorg/cutter) ![GitHub stars](https://img.shields.io/github/stars/rizinorg/cutter?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rizinorg/cutter?style=flat) - Rizin ベースのGUI型リバースエンジニアリング基盤。
- [WerWolv/ImHex](https://github.com/WerWolv/ImHex) ![GitHub stars](https://img.shields.io/github/stars/WerWolv/ImHex?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F12%2F21-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/WerWolv/ImHex?style=flat) - パターン言語を備えた、リバースエンジニア向けのヘックスエディタ。
- [x64dbg/x64dbg](https://github.com/x64dbg/x64dbg) ![GitHub stars](https://img.shields.io/github/stars/x64dbg/x64dbg?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/x64dbg/x64dbg?style=flat) - マルウェア解析やREに使えるWindows向けオープンソースデバッガ。

## コントリビュート

プルリクエストで追加してください。1ツール1行、セクション内はアルファベット順、短く事実に基づく説明を付けます。クラック、ライセンス・DRM回避ツール、マルウェアは受け付けません。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
