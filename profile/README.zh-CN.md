<p align="center">
  <a href="https://optic.chat/">
    <img src="./assets/banner.svg" alt="optic.chat — LensBench" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://optic.chat/"><strong>官方网站</strong></a> ·
  <a href="https://optic.chat/download.html"><strong>下载安装包 (Windows x64)</strong></a> ·
  <a href="https://optic.chat/product.html"><strong>功能全览</strong></a> ·
  <a href="https://optic.chat/quickstart.html"><strong>五分钟上手</strong></a> ·
  <a href="https://github.com/OpticChat/lensbench-mcp"><strong>MCP 启动器</strong></a> ·
  <a href="https://forum.optic.chat"><strong>社区论坛</strong></a> ·
  <a href="https://github.com/OpticChat"><strong>English</strong></a>
</p>

---

### 序列镜头设计与免费 MCP / CLI

**[optic.chat](https://optic.chat/)** 提供桌面光学设计与仿真软件 **[LensBench](https://optic.chat/product.html)**——内置本地光线追迹与优化引擎，以纯文本处方为核心：

- **可读可对比的 `.lens` 处方与 `.zmx` 双向互通**：遵循标准 Zemax 约定（`OBJ=0 … IMA`、面后介质、`mm` / `µm` / `°`），支持 `.zmx` 双向导入导出、32 页专业像差分析四格分屏实时联动（点列图、FFT / 惠更斯 MTF、PSF、波前、Zernike、鬼像与图像仿真），每次计算自动签发确定性证据编号（`ev-…`）。
- **从规格到加工交付全链路**：10 万专利先验的 `Starter` 初始结构推荐、`Proposal` 多路线提议搜索与结构生长、并行探索不覆盖的平铺 Git 版本树、蒙特卡洛公差良率、`Housing` 自动三维结构生成（直出 STEP），以及一键直出 **ISO 10110 / GB/T 13323** 2D 光学与机械工程图（`PDF` + `DXF`）。
- **序列设计免费开放标准 MCP 与 CLI**：通过 [`lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp) 将 Claude Code、Claude Desktop、Cursor、VS Code、OpenAI Codex、Google Antigravity 等外部客户端直连本机 `.lens` 工作区；所有修改支持 `dry_run` 先看最小差异与改前后指标、全程可撤销，不消耗平台额度。

---

### 三维非序列仿真与内核级光线过滤器 DSL

除序列镜组工作台外，LensBench 在同一桌面平台内提供多镜组、多工况三维非序列仿真与杂散光排查：

- **内核级光线过滤器 DSL**：用简洁单行表达式按光学面、零件类型、反射 / 散射模式、入射角（`aoi`）、能量与经过路径精准筛选目标光线，既可在追迹时聚焦关注光路，也方便事后快速剥离鬼像与杂散光（内置 AI 可帮你代写过滤表达式）：

```text
# 按零件类型、反射模式与入射角筛光
part.type = LENS and mode = reflect and aoi between 10 and 45

# 按光学面通配符筛光
face = "phone.S*" and mode = reflect

# 按光线经过路径级联筛光
LENS -> HOUSING -> LENS

# 按能量阈值与探测器像面筛光
power > 1e-4 and aoi < 20 and face.name ~ "IMA"
```

- **三维多镜组与多工况装配**：同空间装配多组序列镜组、棱镜、STL / OBJ 结构网格与 LTRF 光源，支持 3D 操纵柄对齐吸附、原地改镜组与多工况独立切换（[场景模式说明](https://optic.chat/manual/scene.html)）。
- **后台离线续跑、亿级光线与真彩 CIE**：本机离线累加追迹，关页签留后台继续，暂停或重启后从断点无缝续跑至**亿级光线**，直出 **8 数量级对数杂光**与**真彩 CIE** 仿真（[手机镜头杂光仿真教程](https://optic.chat/manual/scene-phone-stray.html)）。
- **路径隔离、光线浏览器与统计对比**：一键「只追此路径」3D 高亮杂光并核对能量去向，光线浏览器逐段查折射率与分裂链，仿真前核对序列与三维模型一致性，改后自动判差异显著性（[LCoS 两段光路对照教程](https://optic.chat/manual/scene-lcos.html)）。

> *场景模式在桌面端使用，内置 AI 可帮你搭建场景、代写过滤表达式与分析结果（新建仿真从个人高级版起，免费版可查看已有结果）。*

---

### 公开仓库

| 仓库 | 说明 |
| :--- | :--- |
| **[`OpticChat/lensbench-mcp`](https://github.com/OpticChat/lensbench-mcp)** | 官方 Model Context Protocol (MCP) 启动器：序列 `.lens` 设计、`.zmx` 互通、光线追迹、MTF、公差与优化 |
| **[`OpticChat/lensbench-releases`](https://github.com/OpticChat/lensbench-releases)** | 官方 Authenticode 数字签名 Windows 10/11 (x64) 桌面安装包全球镜像与 SHA-256 校验值 |

---

### 本地计算与隐私说明

计算在你的电脑上进行，LensBench **永远不上传你的设计文件**（`.lens` 文本与场景项目文件本身）。使用内置 AI、提议、诊断建议等联网功能时，程序会向 `optic.chat` 服务器或后台大模型服务商发送由设计计算出的诊断信息与分析结果；不排除黑客或后台大模型服务商据此逆向出部分或全部设计处方信息。详见 [隐私政策](https://optic.chat/privacy.html) 与 [服务条款](https://optic.chat/terms.html)。

<p align="center">
  <sub>联系我们：<a href="mailto:support@optic.chat">support@optic.chat</a> · <a href="https://optic.chat/">https://optic.chat</a></sub>
</p>
