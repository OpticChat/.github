<p align="center">
  <a href="https://optic.chat">
    <img src="./assets/banner.svg" alt="optic.chat — LensBench: Scene-First Unified Optical Simulation & Lens Design Platform" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://optic.chat/en/"><strong>Website (EN)</strong></a> ·
  <a href="https://optic.chat/"><strong>中文官网</strong></a> ·
  <a href="https://optic.chat/en/download.html"><strong>Download (Windows x64)</strong></a> ·
  <a href="https://optic.chat/en/quickstart.html"><strong>5-Min Quickstart</strong></a> ·
  <a href="https://github.com/OpticChat/lensbench-mcp"><strong>MCP Server</strong></a> ·
  <a href="https://forum.optic.chat"><strong>Community Forum</strong></a>
</p>

---

### About optic.chat & LensBench

**[optic.chat](https://optic.chat)** builds **[LensBench](https://optic.chat/en/product.html)** — a scene-first, multi-group, multi-case unified optical simulation and lens design platform:

- **3D Scene Mode (Desktop + Built-in AI)**: Unifies multi-group optical assemblies with imaging, ghost paths, thermal load, ray filtering, and 100M+ ray stray-light & True Color CIE simulation. Scene mode is used in the desktop app, where built-in AI can help you assemble and analyze scenes.
- **Sequential Lens Workbench (`.lens` DSL)**: Plain-text, Git-diffable prescriptions following standard Zemax conventions (`OBJ=0 … IMA`, post-surface glass, `mm` / `µm` / `°`), bidirectional `.zmx` import/export, 32 live analyses with deterministic `ev-…` evidence IDs, tolerancing, ISO 10110 / GB 2D optical drawings, 3D STEP CAD, and Flat Git version trees.
- **First-Class Free MCP & CLI for Sequential Lens Design**: Connect Claude Code, Claude Desktop, Cursor, VS Code, OpenAI Codex, or Google Antigravity directly to your local sequential `.lens` workspace via [`lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp) with diff-first `dry_run` preview and full undo.

### 关于 optic.chat 与 LensBench

**[optic.chat](https://optic.chat/)** 提供桌面光学仿真与设计软件 **[LensBench](https://optic.chat/product.html)**——场景式、多镜组、多工况的统一光学分析与设计平台：

- **三维场景模式（桌面端 + 内置 AI）**：统一承载多镜组与成像、鬼像、热载、光线过滤及亿级光线杂光与真彩 CIE 仿真。场景模式在桌面端使用，内置 AI 可帮你搭建与分析。
- **序列镜组工作台（`.lens` 纯文本处方）**：遵循标准 Zemax 约定（`OBJ=0 … IMA`、面后介质、`mm` / `µm` / `°`），支持 `.zmx` 双向互通、带确定性证据编号（`ev-…`）的 32 项实时分析、公差良率、ISO 10110 / 国标 2D 光学工程图、3D STEP 结构导出与平铺 Git 版本树。
- **序列设计免费开放 MCP 与 CLI**：通过 [`lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp) 将 Claude Code、Cursor、VS Code、Codex、Antigravity 等外部客户端接入本机序列镜头工作流，所有修改先看差异与前后指标、全程可撤销。

---

### Public Repositories · 公开仓库

| Repository | Description |
| :--- | :--- |
| **[`OpticChat/lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp)** | Official Model Context Protocol (MCP) launcher for sequential `.lens` design, `.zmx` interoperability, ray tracing, MTF, tolerancing & optimization · 官方 MCP 启动器 |
| **[`OpticChat/lensbench-releases`](https://github.com/OpticChat/lensbench-releases)** | Official Authenticode-signed Windows 10/11 (x64) desktop installer releases & SHA-256 checksums · 官方数字签名安装包全球镜像 |

---

### Privacy & Local Computation · 本地计算与隐私说明

Computation runs locally on your computer, and LensBench **never uploads your design files** (`.lens` prescriptions and scene project files themselves stay on your machine). When you use built-in AI, proposals, diagnostic advice, or other online features, diagnostic information and analysis results computed from your design are sent to `optic.chat` servers or backend LLM providers; we cannot rule out that hackers or backend LLM providers could reverse-engineer part or all of your design prescription from that information. See our [Privacy Policy](https://optic.chat/en/privacy.html) and [Terms of Use](https://optic.chat/en/terms.html).

计算在你的电脑上进行，LensBench **永远不上传你的设计文件**（`.lens` 文本与场景项目文件本身）。使用内置 AI、提议、诊断建议等联网功能时，程序会向 `optic.chat` 服务器或后台大模型服务商发送由设计计算出的诊断信息与分析结果；不排除黑客或后台大模型服务商据此逆向出部分或全部设计处方信息。详见 [隐私政策](https://optic.chat/privacy.html) 与 [服务条款](https://optic.chat/terms.html)。

<p align="center">
  <sub>Contact · 联系我们：<a href="mailto:support@optic.chat">support@optic.chat</a> · <a href="https://optic.chat">https://optic.chat</a></sub>
</p>
