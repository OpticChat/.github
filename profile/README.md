<p align="center">
  <a href="https://optic.chat/en/">
    <img src="./assets/banner.svg" alt="optic.chat — LensBench: Unified Sequential Lens Design & 3D Non-Sequential Optical Simulation" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://optic.chat/en/"><strong>Website</strong></a> ·
  <a href="https://optic.chat/en/download.html"><strong>Download (Windows x64)</strong></a> ·
  <a href="https://optic.chat/en/product.html"><strong>Features</strong></a> ·
  <a href="https://optic.chat/en/quickstart.html"><strong>5-Min Quickstart</strong></a> ·
  <a href="https://github.com/OpticChat/lensbench-mcp"><strong>MCP Server</strong></a> ·
  <a href="https://forum.optic.chat"><strong>Forum</strong></a> ·
  <a href="https://github.com/OpticChat/.github/blob/main/profile/README.zh-CN.md"><strong>简体中文</strong></a>
</p>

---

### Sequential Lens Design & Free MCP / CLI

**[LensBench](https://optic.chat/en/product.html)** by **[optic.chat](https://optic.chat/en/)** is a text-first optical lens design workbench with a built-in native ray-tracing and optimization engine:

- **Plain-Text `.lens` Prescriptions & `.zmx` Interoperability**: Git-diffable prescriptions following standard Zemax conventions (`OBJ=0 … IMA`, post-surface glass, `mm` / `µm` / `°`), bidirectional `.zmx` import/export, 32 live analyses in synchronized 4-pane views (Spot, FFT & Huygens MTF, PSF, Wavefront, Zernike, Ghosts, Image Simulation), and deterministic `ev-…` evidence IDs binding every number and plot to the exact prescription and sampling state.
- **From Specs to Manufacturing Deliverables**: `Starter` initial-structure recommendations backed by 100K+ patent priors, multi-route `Proposal` search and structural growth, Flat Git version trees for parallel exploration without overwriting files, Monte Carlo yield tolerancing, automatic `Housing` 3D STEP generation, and direct **ISO 10110 / GB/T 13323** 2D optical and mechanical drawings (`PDF` + `DXF`).
- **Free Standard MCP & CLI**: Connect Claude Code, Claude Desktop, Cursor, VS Code, OpenAI Codex, or Google Antigravity directly to your local `.lens` workspace via [`lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp). Every edit supports `dry_run` diff preview and full undo, with zero `optic.chat` token usage.

---

### 3D Non-Sequential Simulation & Kernel-Level Ray Filter DSL

Alongside sequential lens design, LensBench unifies multi-group 3D assemblies and stray-light analysis in one desktop platform:

- **Kernel-Level Ray Filter DSL**: Pinpoint ghost and stray rays with concise single-line expressions—filter by surface, part type, reflection/scatter mode, angle of incidence (`aoi`), ray power, or ordered path cascades, both **live during tracing** to focus on target paths and **post-run** to isolate stray light (built-in AI can draft filter expressions for you):

```text
# Filter by part type, reflection mode & angle of incidence
part.type = LENS and mode = reflect and aoi between 10 and 45

# Filter by optical surface glob
face = "phone.S*" and mode = reflect

# Filter by ordered ray path cascade
LENS -> HOUSING -> LENS

# Filter by ray power & detector surface
power > 1e-4 and aoi < 20 and face.name ~ "IMA"
```

- **3D Multi-Group & Multi-Case Assemblies**: Combine multiple sequential lens groups, prisms, STL/OBJ mechanical meshes, and LTRF sources in one 3D space—with gizmo alignment/snapping, in-place lens edits, and independent multi-case switching.
- **Background Offline Resume, 100M+ Rays & True Color CIE**: Trace locally offline by rounds, duration, or continuously; keep running in the background after closing a tab, resume seamlessly across pauses or restarts up to **100M+ rays**, and inspect **8-decade log stray light** and **True Color CIE** results.
- **Path Isolation, Ray Browser & Statistical Compare**: Highlight any stray path in 3D (*"Trace This Path Only"*), inspect refractive indices and split chains segment by segment in the Ray Browser, verify sequential-vs-3D consistency, and compare runs with statistical verdicts.

> *Scene mode runs in the desktop app, where built-in AI can help you assemble scenes, draft ray filter expressions, and analyze results (creating new scene simulations starts at Personal Pro; Free views existing results).*

---

### Public Repositories

| Repository | Description |
| :--- | :--- |
| **[`OpticChat/lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp)** | Official Model Context Protocol (MCP) launcher for sequential `.lens` design, `.zmx` interoperability, ray tracing, MTF, tolerancing & optimization |
| **[`OpticChat/lensbench-releases`](https://github.com/OpticChat/lensbench-releases)** | Official Authenticode-signed Windows 10/11 (x64) desktop installer releases & SHA-256 checksums |

---

### Local Computation & Privacy

Computation runs locally on your computer, and LensBench **never uploads your design files** (`.lens` prescriptions and scene project files themselves stay on your machine). When you use built-in AI, proposals, diagnostic advice, or other online features, diagnostic information and analysis results computed from your design are sent to `optic.chat` servers or backend LLM providers; we cannot rule out that hackers or backend LLM providers could reverse-engineer part or all of your design prescription from that information. See our [Privacy Policy](https://optic.chat/en/privacy.html) and [Terms of Use](https://optic.chat/en/terms.html).

<p align="center">
  <sub>Contact: <a href="mailto:support@optic.chat">support@optic.chat</a> · <a href="https://optic.chat/en/">https://optic.chat</a></sub>
</p>
