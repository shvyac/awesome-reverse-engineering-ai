# awesome-reverse-engineering-ai [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md)

**リバースエンジニアリング向けのAI / LLM / MCPツール**を集めたリストです。REA(Reverse Engineer Anything)のようなエージェント基盤、IDA Pro / Ghidra の MCP サーバー、モバイル向けREスキル、それらの土台になる定番ツールを掲載しています。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。プルリクエスト歓迎です。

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

- [AIshihzong/awesome-reverse-engineer-anything](https://github.com/AIshihzong/awesome-reverse-engineer-anything) ![](https://shvyac.github.io/b/AIshihzong/awesome-reverse-engineer-anything.svg) - AIエージェントが分解・再構築した事例集と、REAを実際に使った事例。
- [morluto/awesome-reverse-engineering](https://github.com/morluto/awesome-reverse-engineering) ![](https://shvyac.github.io/b/morluto/awesome-reverse-engineering.svg) - バイナリ・アプリ・ファームウェア・ファイル形式・プロトコル向けのリバースエンジニアリングツールと学習リソース集。
- [zhuyansen/awesome-ai-reverse-engineering](https://github.com/zhuyansen/awesome-ai-reverse-engineering) ![](https://shvyac.github.io/b/zhuyansen/awesome-ai-reverse-engineering.svg) - コーディングエージェント向けのAI REツール集。各リポジトリを確認し、安全性を評価しています。

## オールインワン型エージェント基盤

- [duty1g/x64dbg-mcp-server](https://github.com/duty1g/x64dbg-mcp-server) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/duty1g/x64dbg-mcp-server.svg) - Zig製のx64dbg向けネイティブMCPプラグイン。AIアシスタントからブレークポイント設定、ステップ実行、メモリ読み取りが可能。
- [LING71671/open-reverselab](https://github.com/LING71671/open-reverselab) ![](https://shvyac.github.io/b/LING71671/open-reverselab.svg) - Ghidra・Frida・x64dbg・Rizin をまとめたMCP基盤。100以上のツールと実行可能な知識ベース付き。
- [morluto/rea](https://github.com/morluto/rea) ![](https://shvyac.github.io/b/morluto/rea.svg) - REA。エージェントでアプリの挙動からネイティブバイナリまで何でもリバースエンジニアリングする。
- [sjkim1127/Reversecore_MCP](https://github.com/sjkim1127/Reversecore_MCP) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/sjkim1127/Reversecore_MCP.svg) - Radare2・YARA・LIEF・Capstone を土台にした、エージェント向けのセキュリティ重視MCPサーバー。リバースエンジニアリングとマルウェア解析に対応。

## IDA Pro + MCP

- [blacktop/ida-mcp-rs](https://github.com/blacktop/ida-mcp-rs) ![](https://shvyac.github.io/b/blacktop/ida-mcp-rs.svg) - Rust製のヘッドレスIDA Pro MCPサーバー。
- [HexRaysSA/ida-mcp](https://github.com/HexRaysSA/ida-mcp) ![](https://shvyac.github.io/b/HexRaysSA/ida-mcp.svg) - Hex-Rays 公式の IDA MCP サーバー。
- [MeroZemory/ida-multi-mcp](https://github.com/MeroZemory/ida-multi-mcp) ![](https://shvyac.github.io/b/MeroZemory/ida-multi-mcp.svg) - 1つのMCPエンドポイントで複数バイナリを同時に解析。
- [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) ![](https://shvyac.github.io/b/mrexodia/ida-pro-mcp.svg) - IDA Pro と言語モデルをMCPでつなぐ、最も広く使われているブリッジ。
- [P4nda0s/IDA-NO-MCP](https://github.com/P4nda0s/IDA-NO-MCP) ![](https://shvyac.github.io/b/P4nda0s/IDA-NO-MCP.svg) - 一般的なIDA MCPより軽く高速な代替手段。

## Ghidra + MCP / CLI

- [akiselev/ghidra-cli](https://github.com/akiselev/ghidra-cli) ![](https://shvyac.github.io/b/akiselev/ghidra-cli.svg) - コマンドラインからヘッドレスで解析・逆コンパイルし、エージェント向けにJSON出力。
- [bethington/ghidra-mcp](https://github.com/bethington/ghidra-mcp) ![](https://shvyac.github.io/b/bethington/ghidra-mcp.svg) - 200以上のツールを備えたGhidra MCPサーバー。GUIプラグインとヘッドレスサーバー、バッチ操作、Docker対応。
- [clearbluejar/pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp) ![](https://shvyac.github.io/b/clearbluejar/pyghidra-mcp.svg) - Python(PyGhidra)製のコマンドライン型Ghidra MCPサーバー。
- [cyberkaida/reverse-engineering-assistant](https://github.com/cyberkaida/reverse-engineering-assistant) ![](https://shvyac.github.io/b/cyberkaida/reverse-engineering-assistant.svg) - ReVa。Ghidraでのリバースエンジニアリング作業向けMCPサーバー。
- [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) ![](https://shvyac.github.io/b/LaurieWired/GhidraMCP.svg) - 開いているプログラムをMCP経由でLLMクライアントに公開する、人気のGhidraプラグイン。
- [mrphrazer/ghidra-headless-mcp](https://github.com/mrphrazer/ghidra-headless-mcp) ![](https://shvyac.github.io/b/mrphrazer/ghidra-headless-mcp.svg) - エージェントによる深い解析のためのヘッドレスGhidra MCPサーバー。

## モバイル / Android

- [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) ![](https://shvyac.github.io/b/iBotPeaches/Apktool.svg) - Android APK のリバースエンジニアリングの定番ツール。
- [index-login/MobileRE-Skill](https://github.com/index-login/MobileRE-Skill) ![](https://shvyac.github.io/b/index-login/MobileRE-Skill.svg) - モバイルRE向けのエージェントスキル集。Frida hook、脱殻、DEXダンプ、Ghidra MCP。
- [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) ![](https://shvyac.github.io/b/zinja-coder/jadx-ai-mcp.svg) - JADXにMCPサーバーを組み込み、LLMによるAndroid APK解析を可能にするプラグイン。

## コーディングエージェント向けスキル

- [EncidXVII/claude-reverse-engineering-skill](https://github.com/EncidXVII/claude-reverse-engineering-skill) ![](https://shvyac.github.io/b/EncidXVII/claude-reverse-engineering-skill.svg) - Claude Code などのAIコーディングエージェント向けの汎用リバースエンジニアリングスキル。

## 定番REツール(土台)

上記のAIエージェントの多くが、これらをラップしています。

- [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) ![](https://shvyac.github.io/b/NationalSecurityAgency/ghidra.svg) - NSA製のソフトウェアリバースエンジニアリング基盤。
- [radareorg/radare2](https://github.com/radareorg/radare2) ![](https://shvyac.github.io/b/radareorg/radare2.svg) - UNIX風のリバースエンジニアリング基盤とコマンドラインツール群。
- [rizinorg/cutter](https://github.com/rizinorg/cutter) ![](https://shvyac.github.io/b/rizinorg/cutter.svg) - Rizin ベースのGUI型リバースエンジニアリング基盤。
- [WerWolv/ImHex](https://github.com/WerWolv/ImHex) ![](https://shvyac.github.io/b/WerWolv/ImHex.svg) - パターン言語を備えた、リバースエンジニア向けのヘックスエディタ。
- [x64dbg/x64dbg](https://github.com/x64dbg/x64dbg) ![](https://shvyac.github.io/b/x64dbg/x64dbg.svg) - マルウェア解析やREに使えるWindows向けオープンソースデバッガ。

## コントリビュート

プルリクエストで追加してください。1ツール1行、セクション内はアルファベット順、短く事実に基づく説明を付けます。クラック、ライセンス・DRM回避ツール、マルウェアは受け付けません。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
