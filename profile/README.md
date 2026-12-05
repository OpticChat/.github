<p align="center">
  <a href="https://optic.chat">
    <img src="./assets/banner.svg" alt="optic.chat — LensBench: Scene-First Unified Optical Simulation & Lens Design Platform" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://optic.chat/en/"><strong>Website (EN)</strong></a> ·
  <a href="https://optic.chat/"><strong>中文官网</strong></a> ·
  <a href="https://optic.chat/en/download.html"><strong>Download (Windows x64)</strong></a> ·
  <a href="https://optic.chat/en/product.html"><strong>Features</strong></a> ·
  <a href="https://optic.chat/en/quickstart.html"><strong>5-Min Quickstart</strong></a> ·
  <a href="https://github.com/OpticChat/lensbench-mcp"><strong>MCP Server</strong></a> ·
  <a href="https://forum.optic.chat"><strong>Community Forum</strong></a>
</p>

---

### Non-Sequential 3D Simulation & Kernel-Level Ray Filter DSL · 非序列仿真与内核级光线过滤器

**[LensBench](https://optic.chat/product.html)** brings **3D multi-group, multi-case non-sequential ray tracing** and **sequential lens design** into one unified workbench:

- **Kernel-Level Ray Filter DSL (`内核级光线过滤器 DSL`)**: Pinpoint every ghost and stray ray with concise single-line expressions—filter by optical surface, part type, reflection/scatter mode, angle of incidence (`aoi`), ray power, or ordered path cascade, both **live during tracing** to focus on target paths and **post-run** to isolate stray light (built-in AI can also draft filter expressions for you):

```text
# Filter by part type, reflection & incidence angle · 按零件类型、反射与入射角筛光
part.type = LENS and mode = reflect and aoi between 10 and 45

# Filter by surface glob · 按光学面通配符筛光
face = "phone.S*" and mode = reflect

# Filter by ordered ray path cascade · 按光线经过路径级联筛光
LENS -> HOUSING -> LENS

# Filter by power threshold & detector surface · 按能量阈值与探测器像面筛光
power > 1e-4 and aoi < 20 and face.name ~ "IMA"
```

- **3D Multi-Group & Multi-Case Scene · 三维多镜组与多工况场景**: Combine multiple sequential lens groups, prisms, STL/OBJ mechanical meshes, and LTRF light sources in one 3D space—with 3D gizmo alignment/snapping, in-place lens group edits, and independent multi-case switching ([Scene Guide](https://optic.chat/manual/scene.html)).
- **Background Offline Resume, 100M+ Rays & True Color CIE · 后台离线续跑、亿级光线与真彩 CIE**: Accumulate rays locally offline by rounds, duration, or continuously; close the tab to keep tracing in the background, pause or restart and resume seamlessly from checkpoints up to **100M+ rays**, and inspect **8-decade log stray light** and **True Color CIE** results ([Phone Camera Stray-Light Walkthrough](https://optic.chat/manual/scene-phone-stray.html)).
- **Path Isolation, Ray Browser & Statistical Compare · 路径隔离、光线浏览器与统计对比**: One-click *"Trace This Path Only"* highlights any stray path in 3D and verifies energy budgets; the Ray Browser inspects refractive indices and split chains segment by segment, checks sequential-vs-3D consistency before runs, and evaluates statistical significance across changes ([LCoS Two-Group Walkthrough](https://optic.chat/manual/scene-lcos.html)).

> *Scene mode runs in the desktop app, where built-in AI can help you assemble scenes, draft ray filter expressions, and analyze results (creating new scene simulations starts at Personal Pro; Free views existing results).*
> *场景模式在桌面端使用，内置 AI 可帮你搭建场景、代写过滤表达式与分析结果（新建仿真从个人高级版起，免费版可查看已有结果）。*

---

### Sequential Lens Workbench & Free MCP/CLI · 序列镜组设计与免费 MCP/CLI

- **Plain-Text `.lens` Prescriptions & Evidence IDs · 纯文本处方与确定性证据 id**: Git-diffable `.lens` prescriptions following standard Zemax conventions (`OBJ=0 … IMA`, post-surface glass, `mm` / `µm` / `°`), bidirectional `.zmx` import/export, 32 live analyses in synchronized 4-pane views, and deterministic `ev-…` evidence IDs on every metric and plot.
- **Starter, Proposal, Tolerancing & 2D/3D Deliverables · 起点、提议、公差与工程图交付**: 100K+ patent priors (`Starter`), multi-route `Proposal` search & structural growth, Flat Git version trees, Monte Carlo yield tolerancing, automatic `Housing` 3D STEP generation, and direct **ISO 10110 / GB/T 13323** 2D optical & mechanical drawings (`PDF` + `DXF`).
- **Free Standard MCP & CLI for Sequential Design · 序列设计免费开放 MCP 与 CLI**: Connect Claude Code, Claude Desktop, Cursor, VS Code, OpenAI Codex, or Google Antigravity to your local sequential `.lens` workspace via [`lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp)—every edit supports `dry_run` diff preview and full undo without consuming `optic.chat` AI quota.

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
