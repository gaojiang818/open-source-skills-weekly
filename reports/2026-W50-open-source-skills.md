# 开源 AI Agent Skills / MCP 周报 · 第 7 期（2026-W50）

> **周期**：2026-12-06 → 2026-12-12（ISO 周次 W50）  
> **时区**：Asia/Shanghai（UTC+8）  
> **调研日**：2026-12-07  
> **范围**：完全开源、可二次开发（优先 MIT / Apache-2.0 / BSD）；覆盖 Agent Skills 标准与生态、Skills↔MCP 桥接、热门 MCP Server  
> **Star 来源**：cursor-github `get_repository` / `search_repositories`（连接账户 gaojiang818）于 **2026-12-07** 拉取；文中标注为「已核实」。  
> **相对上期**：对比 [`reports/2026-W49-open-source-skills.md`](./2026-W49-open-source-skills.md)（调研日 2026-11-30）已核实 Stars。  
> **出刊说明**：W45、W47、W48、W49 的 PR 仍未合入 main；本期从 W49 分支续写为第 7 期。Δ 为约 **7 日**短窗。

---

## 本期速览

| 信号 | 内容 |
|------|------|
| 相对 W49 | 主榜前 12 名次**未变**。合计约 **+7,676 stars**（约 7 日短窗）。`anthropics/skills`（**+2,814**）仍领涨；`ChromeDevTools/chrome-devtools-mcp`（**+1,520**）与 `NVIDIA/SkillSpector`（**+784**）次之。Chrome DevTools MCP 与 Context7 的星差由上期约 5,824 再收至约 **4,636**；SkillSpector 对规范仓的领先由约 450 扩至约 **1,057** |
| 标准 / 协议层 | 规范仓 `agentskills/agentskills` 已连续**三周**无新推送（最近推送仍约 **2026-11-05 03:47 Asia/Shanghai**）。周边继续按 MCP skills extension 出货：Context7 本窗口把 team skill 调用上报到 Skills over MCP 管理页，并在读到 `SKILL.md` 时计为已加载；stdio / 自托管也可下发新的 MCP instructions 与 `alwaysLoad`。`anthropics/skills` 在上期停更后于本窗口两次更新 **claude-api** skill |
| 安全 | 官方参考合集 `modelcontextprotocol/servers` 发布 **v2.7.0**（约 **2026-12-05 17:05 Asia/Shanghai**）：一次修复 **32** 条安全公告（5 严重 / 11 高 / 9 中 / 7 低），以 `mcp-server-git` 为主。请将 `mcp-server-git`、`mcp-server-fetch`、`mcp-server-time` 升至 **2026.12.5**，`@modelcontextprotocol/server-filesystem` 升至 **2.4.2**，`@modelcontextprotocol/server-memory` 升至 **2.2.3**，`@modelcontextprotocol/server-everything` 升至 **2.4.1**，`@modelcontextprotocol/server-sequential-thinking` 升至 **2.2.1**。日期版本的包仍需**显式**安装上述版本。memory 有行为变化：记忆文件目录不存在时，读工具改为报错而不再返回空图。Windows 上 filesystem「先改再改回」的交换漏检，上期已提示，v2.7.0 **未声称**修复该点 |
| 活跃推送（W49 调研日之后） | `anthropics/skills`（claude-api skill 两轮更新）、`browser-use/browser-use`（**1.0.10** / **1.0.11**，随后清洗遥测密钥）、`ChromeDevTools/chrome-devtools-mcp`（**v1.15.0** 及随后的无障碍快照 / `--rpc-timeout`）、`modelcontextprotocol/servers`（**v2.7.0**）、`upstash/context7`（**@upstash/context7-mcp@4.9.6**）、`NVIDIA/SkillSpector`（**v2.13.8** / **v2.13.9**）、`github/github-mcp-server`（PR auto-merge 工具，尚未发新版）、`yamadashy/repomix`（tar v8 安全修复）、`DeusData/codebase-memory-mcp`、`punkpeye/awesome-mcp-servers`、`mcp-use/mcp-use`（**2.13.1**）、`mobile-next/mobile-mcp`（**1.0.21**）、`awslabs/mcp`、`firecrawl/firecrawl-mcp-server`、`yusufkaraaslan/Skill_Seekers` 等。`agentskills/agentskills`、`obsidianmd/obsidian-skills`、`VoltAgent/awesome-agent-skills` 默认分支本窗口无新提交。`microsoft/playwright-mcp` 仅有文档与 CI 依赖更新，正式版仍为 **v0.0.86** |
| 新晋入主榜？ | **无**。检索仍大量涌入高星单仓 Skill / Agent harness / 垂直 skill 包。`oraios/serena`（**32,014**）已超过主榜 #10–#12，许可口径不变，暂不入榜。`obsidianmd/obsidian-skills`（**56,799**，短窗 **+1,753**）仍为垂直 skill 包；若按星数可排在 Chrome DevTools MCP 与 DeusData 之间，口径不变故不入主榜。附录仓 `Ryze-AI-Adgent/open-seo-mcp-skills` 已重命名为 [`open-seo-mcp-claude-skills`](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) |
| 二次开发注意 | 仓库级无 SPDX 的情况未变（`anthropics/skills`、`modelcontextprotocol/servers`）；Serena 组合分发实质走 GPL-3.0-or-later。使用官方参考 Server 的请优先升级到 v2.7.0 对应包版本。v2.7.0 起部分 npm 包会附带仓库根目录 LICENSE，但不改变仓库级 SPDX 仍为 NOASSERTION 的事实 |

### 相对 W49 · Stars 差异表（已核实）

| 项目 | W49 | W50 | Δ |
|------|-----|-----|---|
| anthropics/skills | 202,346 | **205,160** | +2,814 |
| browser-use/browser-use | 122,353 | **122,907** | +554 |
| punkpeye/awesome-mcp-servers | 98,655 | **98,887** | +232 |
| modelcontextprotocol/servers | 92,354 | **92,605** | +251 |
| upstash/context7 | 65,657 | **65,989** | +332 |
| ChromeDevTools/chrome-devtools-mcp | 59,833 | **61,353** | +1,520 |
| DeusData/codebase-memory-mcp | 49,335 | **49,708** | +373 |
| microsoft/playwright-mcp | 40,313 | **40,614** | +301 |
| github/github-mcp-server | 34,850 | **35,027** | +177 |
| yamadashy/repomix | 29,512 | **29,673** | +161 |
| NVIDIA/SkillSpector | 28,208 | **28,992** | +784 |
| agentskills/agentskills | 27,758 | **27,935** | +177 |

> 说明：W49→W50 调研间隔约 7 天；Δ 为短窗变化，不作趋势外推。主榜名次与上期相同。Chrome DevTools MCP 与 Context7 的星差由上期约 5,824 收至约 **4,636**。

---

## 精选清单（按已核实 Stars 降序，共 12）

### 1. anthropics/skills

| 字段 | 内容 |
|------|------|
| **一句话** | Anthropic 官方示范 Agent Skills 合集（`SKILL.md` + 脚本/资源），是学习 Skills 形态的第一站 |
| **Stars** | **205,160**（已核实） |
| **许可证** | **仓库级无统一 SPDX**（根目录仍无 `LICENSE`）；各 skill 目录多为 **Apache-2.0**（含已改开源的 Office skill）。二次开发请继续分目录核对 LICENSE |
| **最新更新亮点** | 本窗口两次更新 **claude-api** skill。**#2327**（约 **2026-12-02 07:11 Asia/Shanghai**）：对齐公开文档中的 Claude Fable 5.2 / Mythos 5.2、API 版本 **2026-10-21**、模型退役说明，以及新 Agent 默认走 Managed Agents；并新增 message threads、OpenTelemetry、延迟优化，以及 Google Cloud 上 Anthropic 托管模型等指南。**#2335**（约 **2026-12-05 01:28 Asia/Shanghai**）：补充 harness audit、图像坐标（vision）与各语言 SDK 示例，并修正工具循环、审批与 container 在请求间的保留。仓库最近推送约 **2026-12-05 01:28 Asia/Shanghai**。短窗星数仍 **+2,814** |
| **仓库** | https://github.com/anthropics/skills |

### 2. browser-use/browser-use

| 字段 | 内容 |
|------|------|
| **一句话** | 开源 Python AI 浏览器 Agent 库，并提供本地 stdio MCP（`browser-use --mcp`）与云端 MCP 端点 |
| **Stars** | **122,907**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版 **1.0.11**（约 **2026-12-02 22:40 Asia/Shanghai**）：升级 `browser-harness` **0.1.14**，CLI 与 MCP 可接收 captcha 事件；`--mcp` 走 `browser_exec`（PR [#6434](https://github.com/browser-use/browser-use/pull/6434)、[#6419](https://github.com/browser-use/browser-use/pull/6419)）。此前 **1.0.10**（约 **2026-11-30 15:21 Asia/Shanghai**）仅将 Pillow 钉到 **13.0.0** 并带上对应 harness，无源码功能变更。发布后主分支合入遥测字符串清洗：去掉 Browser Use Key、CDP token、webhook secret 与 JWT（PR [#6623](https://github.com/browser-use/browser-use/pull/6623)），以及 `rotate_proxy` 从 zoned CDP host 读取 browser id（PR [#6625](https://github.com/browser-use/browser-use/pull/6625)），尚未打新标签。仓库最近推送约 **2026-12-06 12:32 Asia/Shanghai** |
| **仓库** | https://github.com/browser-use/browser-use |

### 3. punkpeye/awesome-mcp-servers

| 字段 | 内容 |
|------|------|
| **一句话** | 社区最大 MCP Server 精选目录（按类别收录），二次开发前的「选型索引」 |
| **Stars** | **98,887**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最近推送约 **2026-12-04 02:56 Asia/Shanghai**；本窗口继续收录社区 Server（如 Relay Agent Service、MOGA 动态图形、Just MCP Work、AccessProof、memory-v.2、editin-record 等），并鼓励 README 指向 Glama 列表与 MCP Inspector |
| **仓库** | https://github.com/punkpeye/awesome-mcp-servers |

### 4. modelcontextprotocol/servers

| 字段 | 内容 |
|------|------|
| **一句话** | MCP 官方参考 Server 合集（文件系统、Git、记忆、顺序思考等参考实现） |
| **Stars** | **92,605**（已核实） |
| **许可证** | GitHub 显示 **NOASSERTION**；文档称**新贡献 Apache-2.0**，存量部分仍为 **MIT**——分目录核对 LICENSE。v2.7.0 起 everything / memory / sequential-thinking / filesystem 的 npm 包会附带仓库根目录 LICENSE，不改变仓库级 SPDX |
| **最新更新亮点** | 最新发布 **v2.7.0**（约 **2026-12-05 17:05 Asia/Shanghai**），一次修复 **32** 条安全公告。`mcp-server-git` **2026.12.5** 占绝大多数，包括 5 条严重项：经 `git_merge` / `git_branch` 运行仓库配置的 `gpg.program`（[GHSA-3r4g-w7c3-fqrx](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3r4g-w7c3-fqrx)）；`git_add` 在 gitlink mode 非 160000 时运行 submodule filter（[GHSA-72h3-v69g-xwxj](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-72h3-v69g-xwxj)）；不可展开的 sparse index 让 submodule filter 执行（[GHSA-crwj-9h86-9238](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-crwj-9h86-9238)）；`harden_repo` 忽略 `core.worktree` 以致仓库自定义 filter 仍会运行（[GHSA-pjvq-3c9r-6h2q](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-pjvq-3c9r-6h2q)）；`--repository` 检查的是裸仓、实际跑的却是隐藏 `.git` 的 filter（[GHSA-xg98-h8vw-5545](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-xg98-h8vw-5545)）。另有多条高危项涉及 submodule / hook / 符号链接逃逸出 `--repository`。filesystem **2.4.2** 修复大小写不敏感 Linux 挂载上的 `--read-only-dir` 绕过（[GHSA-74fx-4rhc-wgcp](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-74fx-4rhc-wgcp)）及若干符号链接路径问题。fetch **2026.12.5** 修 HTML 转 Markdown 与 robots.txt 造成的内存/挂起问题。memory **2.2.3** 修保存时经预置符号链接泄露目标（[GHSA-72p8-6x4x-6673](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-72p8-6x4x-6673)）；**行为变化**：记忆文件目录不存在时，`read_graph` / `search_nodes` / `open_nodes` 改为报出路径错误，不再返回空图。everything **2.4.1** 修 gzip 资源内存 DoS。完整清单见 [v2.7.0 发布说明](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0)。仓库最近推送约 **2026-12-05 16:56 Asia/Shanghai** |
| **仓库** | https://github.com/modelcontextprotocol/servers |

### 5. upstash/context7

| 字段 | 内容 |
|------|------|
| **一句话** | 为编码 Agent 拉取**版本锚定**的库文档与示例；同时支持 **MCP** 与 **CLI + Skills** 两种接入 |
| **Stars** | **65,989**（已核实） |
| **许可证** | **MIT**（注意：本仓库主要是 MCP/CLI 客户端侧；爬取与后端为私有） |
| **最新更新亮点** | 仓库最近推送约 **2026-12-06 19:07 Asia/Shanghai**。MCP 包已发至 **@upstash/context7-mcp@4.9.6**（约 **2026-12-06 19:08 Asia/Shanghai**）；CLI `ctx7` 仍为上期的 **0.13.1**，本窗口无新 CLI 标签。本窗口 4.9.2–4.9.6 的可见变化包括：把 team skill 调用上报到 Skills over MCP 管理页；在读到该 skill 的 `SKILL.md` 时计为已加载；把新的 MCP instructions 与 `alwaysLoad` 提供给 stdio / 自托管 Server；代码工具的 `repo` 参数可接受任意公开 GitHub 仓库；并在托管 MCP 上对 Server instructions 做 A/B（促使 Agent 更常调用 Context7）。另补充 On-Prem 出站连接清单、密钥轮换 / AWS ECS / ADFS SAML，以及实验性工具可在控制台 Tools 页打开等文档 |
| **仓库** | https://github.com/upstash/context7 |

### 6. ChromeDevTools/chrome-devtools-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 官方 Chrome DevTools MCP：让 Agent 控制/检视真实 Chrome（调试、性能、自动化） |
| **Stars** | **61,353**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版 **v1.15.0**（约 **2026-12-02 20:51 Asia/Shanghai**）：把上期主分支已出现的能力一并发版——agents plugin marketplace、Codex 插件清单、`--sessionId` / `CHROME_DEVTOOLS_SESSION_ID`、`--idleTimeout`（空闲后停止 CLI daemon 或关闭/断开浏览器）、`get_devtools_comments` 的 `includeTransmitted`，以及 inspect-in-devtools 默认监视 DevTools 评论、CLI 参数与 daemon 运行时校验、把 `chrome-devtools-cli` skill 拆成核心与 references 等。发布后主分支（约至 **2026-12-03 23:53 Asia/Shanghai**）继续迭代：元素范围的无障碍快照（PR [#3506](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3506)）、`--rpc-timeout`（工具 `--timeout` 不再延长 CLI 等待，PR [#3639](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3639)），以及新文档检测、取消的 `evaluate_script` 结算等修复。短窗星数 **+1,520**，与 Context7 的差距收至约 **4,636** |
| **仓库** | https://github.com/ChromeDevTools/chrome-devtools-mcp |

### 7. DeusData/codebase-memory-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 本地代码智能图：把代码/文档/基础设施连成持久图，经 MCP 暴露给 Agent，并支持变更感知测试选择 |
| **Stars** | **49,708**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v0.12.1**（2026-10）。本窗口持续高频迭代（Dart 成员行与语义索引、Rust 宏/LSP 修复、搜索路径、发布流程的 VirusTotal 策略等）。仓库最近推送约 **2026-12-07 07:58 Asia/Shanghai** |
| **仓库** | https://github.com/DeusData/codebase-memory-mcp |

### 8. microsoft/playwright-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | Microsoft 官方 Playwright MCP：浏览器导航、点击、填表、截图等——社区高频「默认安装」之一 |
| **Stars** | **40,614**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版仍为 **v0.0.86**（上期已报）。本窗口默认分支仅有 README 错字修正与 GitHub Actions 依赖更新，无功能提交。最近提交约 **2026-12-02 06:33 Asia/Shanghai** |
| **仓库** | https://github.com/microsoft/playwright-mcp |

### 9. github/github-mcp-server

| 字段 | 内容 |
|------|------|
| **一句话** | GitHub 官方 MCP：Issues / PRs / Actions / 代码搜索等仓库操作一站接入 Agent |
| **Stars** | **35,027**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v2.3.0**（上期已报）。本窗口主分支合入实验性/新增的 **pull request auto-merge** 工具（PR [#3986](https://github.com/github/github-mcp-server/pull/3986)），以及 Antigravity CLI 的 MCP 配置说明（PR [#3961](https://github.com/github/github-mcp-server/pull/3961)），其余多为依赖更新，尚未打新版本标签。仓库最近推送约 **2026-12-04 21:47 Asia/Shanghai** |
| **仓库** | https://github.com/github/github-mcp-server |

### 10. yamadashy/repomix

| 字段 | 内容 |
|------|------|
| **一句话** | 把整个仓库打包成对 LLM 友好的单个文件，并提供 `--mcp` 接入 |
| **Stars** | **29,673**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v1.19.0**（MCP 已迁 TS SDK v2，此前已报）。本窗口将 `tar` 升级到 v8 以应对符号链接逃逸类公告，并做输出写入分块与 token 计数缓存等性能整理；其余多为依赖与网站更新。仓库最近推送约 **2026-12-06 16:27 Asia/Shanghai** |
| **仓库** | https://github.com/yamadashy/repomix |

### 11. NVIDIA/SkillSpector

| 字段 | 内容 |
|------|------|
| **一句话** | Agent Skills 安全扫描器：安装前检测恶意模式、提示注入、数据外泄与供应链风险（支持 Claude Code / Codex / MCP skills） |
| **Stars** | **28,992**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版 **v2.13.9**（约 **2026-12-04 18:23 Asia/Shanghai**）。**v2.13.8**（约 **2026-12-02 12:45 Asia/Shanghai**）纳入上期主分支已见的多项能力并再修复：检查 Python zipapp（`.pyz` / `.pyzw`）与 ZIP64、把 `.whl` 视为 ZIP 容器、识别字面量 Markdown 围栏示例、检测 Ruby/Go HTTP 客户端上传、报告会关闭 Agent 沙箱的捆绑设置、递归 SARIF 指向产生它的 skill 文件，以及 Windows 扫描启动时列出被策略拦截的原生模块等。**v2.13.9** 为维护线补丁：避免扫描/基线输出路径别名覆盖 AISOP 输入、畸形链接后继续扫描、在有效 JSON 位置报告 MCP 发现、恢复 Markdown 围栏与长文本的有界处理，并恢复 2.13.6 的原生 OpenAI / Anthropic 默认模型（可用 `SKILLSPECTOR_MODEL` 覆盖）；同时保留本地 OSV 快照扫描与每包版本 64 条公告上限。仓库最近推送约 **2026-12-04 17:47 Asia/Shanghai**。短窗星数 **+784**，对规范仓的领先扩至约 **1,057** |
| **仓库** | https://github.com/NVIDIA/SkillSpector · 文档 https://docs.nvidia.com/skills/scanning-agent-skills |

### 12. agentskills/agentskills

| 字段 | 内容 |
|------|------|
| **一句话** | **Agent Skills 开放标准**（规范 + 文档）：`SKILL.md` 格式、渐进披露、跨产品互操作的「规范源」 |
| **Stars** | **27,935**（已核实） |
| **许可证** | **Apache-2.0**（代码与规范）；文档 **CC-BY-4.0**（不含规范） |
| **最新更新亮点** | 本窗口仍**无新提交**，已连续三周。最近推送仍约 **2026-11-05 03:47 Asia/Shanghai**。规范本身未改，但周边实现继续按 MCP skills extension 出货（Context7 4.9.2–4.9.6 的 team skill 上报与 `SKILL.md` 加载计数、stdio / 自托管 instructions 等）。短窗 **+177**，与 SkillSpector 的星差继续拉大 |
| **仓库** | https://github.com/agentskills/agentskills · 站点 https://agentskills.io |

#### 附：同赛道小而美 / 桥接 / 本周关注（未进主榜）

| 项目 | Stars（已核实） | 许可证 | 备注 | 链接 |
|------|----------------|--------|------|------|
| obsidianmd/obsidian-skills | 56,799 | MIT | 仍为垂直 skill 包，不入主榜；短窗 **+1,753**。本窗口默认分支无新提交，最新正式版仍为 **1.2.3**（上期已报） | https://github.com/obsidianmd/obsidian-skills |
| VoltAgent/awesome-agent-skills | 37,866 | MIT | Skills 侧精选目录；Δ=+218；最近推送仍约 **2026-11-29 20:06 Asia/Shanghai**，本窗口默认分支无新提交 | https://github.com/VoltAgent/awesome-agent-skills |
| oraios/serena | 32,014 | 分组件：SolidLSP **MIT**，应用 **GPL-3.0-or-later**（组合分发走 GPL；GitHub SPDX=NOASSERTION） | 星数已超主榜 #10–#12；Δ=+189。本窗口仅有一则 ext 用法示例；最新正式版仍为 v2.1.0；许可口径不变，暂不入榜 | https://github.com/oraios/serena |
| googleapis/mcp-toolbox | 17,127 | Apache-2.0 | Google 官方开源的数据库 MCP Toolbox（BigQuery / Postgres / MySQL / MongoDB 等）。按口径可作官方 Server 观察，本周不改主榜，列入附录备忘 | https://github.com/googleapis/mcp-toolbox |
| yusufkaraaslan/Skill_Seekers | 15,421 | MIT | 文档站/GitHub/PDF → Claude Skill；Δ=+32。最新正式版仍为 **v3.11.0**。本窗口在 `development` 默认分支修复原生 Anthropic 请求不应带 temperature、以及 enhancement 默认改用当前 Claude Sonnet | https://github.com/yusufkaraaslan/Skill_Seekers |
| Ryze-AI-Adgent/open-seo-mcp-claude-skills | 11,665 | MIT | 原仓库名 `open-seo-mcp-skills` 已重定向至此。Δ=+952。本窗口提交为「Ryze update P07」与流程预览视频（约 **2026-12-03 08:15 Asia/Shanghai**）；星数增长仍明显快于代码体量，继续观察、不入主榜 | https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills |
| mobile-next/mobile-mcp | 11,151 | Apache-2.0 | 移动端 MCP；Δ=+167；最新 **1.0.21**（约 **2026-11-30 23:01 Asia/Shanghai**）：升级 mobilewright 0.0.73 / mobilecli 1.0.25；修复 iOS 真机未装 agent 时的设备信息、`mobile_set_orientation`、跳过已吊销证书重签；Android 真机录屏取消 180 秒上限且文件约小 5 倍，并修 adb 路径、剪贴板与无 label WebView 等。仓库 `pushed_at` 约 **2026-12-07 02:51 Asia/Shanghai**，默认分支在 1.0.21 之后未见新提交 | https://github.com/mobile-next/mobile-mcp |
| mcp-use/mcp-use | 11,057 | MIT | 全栈 MCP 框架；Δ=+40；可见正式版 **2.13.1**（约 **2026-12-03 10:13 Asia/Shanghai**；同窗先有 **2.13.0**）。发布说明较简，另有文档不再把 Code Mode executor 写成 sandbox | https://github.com/mcp-use/mcp-use |
| awslabs/mcp | 9,997 | Apache-2.0 | AWS 官方开源 MCP Servers 合集；Δ=+25。GitHub Releases 最新标签 **2026.12.20261203101533**（约 **2026-12-03 19:14 Asia/Shanghai**）。本窗口可见 Redshift Serverless Express Configuration、将 amazon-qindex MCP 标为弃用并指向 AWS MCP Server、Postgres SQL 解析器改进、pricing 成本报告经 descriptor-anchored open 写入，以及 EKS CloudWatch 日志 `filter_pattern` 指引等 | https://github.com/awslabs/mcp |
| firecrawl/firecrawl-mcp-server | 8,008 | MIT | Firecrawl 官方爬取/搜索 MCP；Δ=+57。主分支 `package.json` 版本仍为 **3.42.0**（上期已见 chore release）；GitHub Releases 页最新标签仍为 v3.36.1，请以包版本/主分支为准。本窗口补充 `formats: ["pdf"]` / `["file"]` 返回原始文件、research 的 fullText 状态、Alexandria 拒识回传，以及连接断开时的结构化错误等。最近推送约 **2026-12-07 07:43 Asia/Shanghai** | https://github.com/firecrawl/firecrawl-mcp-server |
| BrowserMCP/mcp | 7,454 | Apache-2.0 | 控制本机浏览器的 MCP；Δ=+24；最近推送仍约 2026-11-13 00:35 Asia/Shanghai | https://github.com/BrowserMCP/mcp |
| google/elephant-goldfish-model | 25,508 | Apache-2.0 | Google 官方开源的 Agent 设计/评审插件（带 agent-skills topic）。属官方垂直插件/skill 包，不入主榜，本周仅作观察 | https://github.com/google/elephant-goldfish-model |
| google-labs-code/stitch-skills | 16,976 | Apache-2.0 | 与 Stitch MCP 配合的 Agent Skills 库，声称遵循 Agent Skills 开放标准。垂直 skill 包，不入主榜 | https://github.com/google-labs-code/stitch-skills |
| QianjieTech/Open-ClaudeSkill | 46 | Apache-2.0 | Skills→任意 MCP Client；最近推送停留在 2025-11，偏静 | https://github.com/QianjieTech/Open-ClaudeSkill |
| aviddiviner/skillsmcp | 27 | MIT | Skills MCP 暴露；最近推送约 2026-04-08，偏静 | https://github.com/aviddiviner/skillsmcp |
| olaservo/skilljack-mcp | 22 | MIT | Skills↔MCP 桥；最新正式版仍为 **0.15.2**；仓库 `pushed_at` 约 **2026-12-06 07:42 Asia/Shanghai**，默认分支在本窗口未见新提交 | https://github.com/olaservo/skilljack-mcp |
| sohutv/agent-skills-mcp | 11 | Apache-2.0 | 规范对齐的 Skills MCP；仍偏静 | https://github.com/sohutv/agent-skills-mcp |

> **星数异常备忘（已核实但不入榜）**：本周检索仍可见大量高星单仓 Skill / harness / 垂直包，例如 `thedotmack/claude-mem`（**122,017**，Apache-2.0，Δ=+1,351）、`paperclipai/paperclip`（**119,995**，MIT，open issues 约 6,715，Δ=+1,782）、`tt-a1i/archify`（**104,590**，Apache-2.0，Δ=+3,131）、`Egonex-AI/Understand-Anything`（**95,664**，MIT，Δ=+747）。更宽泛的 `topic:agent-skills` 还出现星数异常偏高的条目（如 `morluto/rea` **491,458** 星，Δ=+8,091）。它们超出本刊「基础设施 / 标准 / MCP Server / Skills↔MCP 桥接」主榜口径；部分增长曲线与 issue 体量仍需警惕刷星。后续仅当其沉淀为清晰的 Skills 标准基建 / MCP 桥 / 官方级 Server 时再评估。

> 检索备忘：`topic:claude-skills` / `topic:agent-skills` 与宽泛关键词会混入垂直 skill 商店、营销 skill 包与 awesome 列表；本刊只保留可二次开发的 Skills/MCP 相关仓，并逐仓 `get_repository` 核实 Stars 与许可证。

---

## Top 3 Demo 说明

> 对应榜单 **#1 / #2 / #5**（#3/#4 为目录/合集，交互 demo 价值较低；改用同属「单仓产品」且热度极高的 Context7）。  
> Top3 与 W49 相同，故**更新既有静态页 footer 为 W50**并微调星数与版本文案：`demos/demo-01-agent-skills.html`、`demo-02-browser-use.html`、`demo-03-context7.html`。

### Demo 1 — Agent Skills 渐进披露（对应 #1 anthropics/skills / 规范 #12）

**核心流程（Mermaid）**

```mermaid
sequenceDiagram
  participant Host as Agent Host
  participant Meta as skill 元数据<br/>(name/description)
  participant Full as SKILL.md 全文
  participant Res as scripts/refs
  Host->>Meta: 启动时只加载 name+description
  Note over Host: 上下文极小，避免 skill 海啸
  Host->>Full: 任务匹配后 activate / read SKILL.md
  Full->>Res: 按需再读 scripts、模板、参考文档
  Res-->>Host: 按说明书执行任务
```

**二次开发要点**：实现「目录扫描 → 元数据索引 → 按需读全文」三层即可兼容 Claude Code / Cursor 等；不要在 initialize 时把所有 `SKILL.md` 塞进 system prompt。安装第三方 skill 前可先过 SkillSpector（现为 v2.13.9，并可跟官方 MCP Registry 稳定 API）。规范仓已连续三周无新提交；官方示范仓本周更新了 claude-api skill（Fable 5.2、harness audit、vision 坐标与 SDK 示例）。Context7 4.9.2+ 继续按 MCP skills extension 出货。Office skill 仍以目录内 `LICENSE.txt` 为准。

### Demo 2 — browser-use MCP（对应 #2）

**核心流程**

```mermaid
flowchart LR
  A[用户任务:<br/>打开页面并提取信息] --> B[MCP Client]
  B --> C[browser-use MCP<br/>stdio / cloud]
  C --> D[真实浏览器会话]
  D --> E[DOM/截图/文本结果]
  E --> B --> F[Agent 汇总答复]
```

**二次开发要点**：本地用 `uvx --from 'browser-use[cli]' browser-use --mcp`；云端走带 API Key 的 HTTP MCP。MCP 负责「手」，Skills 可另附「怎么测登录流」等规程。本周可对照 browser-use **1.0.11**（CLI/MCP captcha 事件，`browser-harness` 0.1.14）；主分支随后还清洗遥测中的密钥，建议跟踪下一标签。Playwright MCP 仍为 **v0.0.86**。Chrome DevTools MCP 已发 **v1.15.0**，并增加元素范围无障碍快照与 `--rpc-timeout`。

### Demo 3 — Context7 文档注入（对应 #5）

**核心流程**

```mermaid
sequenceDiagram
  participant U as 用户/Agent
  participant C7 as Context7 MCP
  participant Idx as 文档索引
  U->>C7: resolve-library-id(libraryName, query)
  C7->>Idx: 模糊名 → /org/project 风格 ID
  Idx-->>C7: libraryId 候选（不再附带版本列表）
  U->>C7: query-docs(libraryId, query, version?)
  C7-->>U: 版本锚定的 docs + 代码示例
```

**二次开发要点**：先 `resolve-library-id` 再 `query-docs`；**库版本为独立入参**（`query-docs` 的 `version` / `ctx7 docs --tag`），不要再指望 `resolve-library-id` 返回版本列表。`@upstash/context7-mcp@4.9.6` 会经 MCP skills extension 下发 teamspace 已安装的 Skills，并在读到 `SKILL.md` 时计为已加载；stdio / 自托管也可拿到新的 instructions 与 `alwaysLoad`。代码工具的 `repo` 现可指向任意公开 GitHub 仓库。配置里未展开的 `${CONTEXT7_API_KEY}` 仍会被当作无 Key；实验性工具可在控制台 Tools 页打开。

---

## 二次开发速查

| 目标 | 建议起点 | 许可证友好度 |
|------|----------|--------------|
| 实现 / 扩展 Skills 规范 | `agentskills/agentskills`（AAIF / LF Projects 系列项目；已连续三周规范仓无新提交） | Apache-2.0 ✅ |
| 抄示范 skill（含文档编辑类） | `anthropics/skills` 各目录（Office skill 为 Apache-2.0；本窗口更新了 claude-api skill） | 分目录核对 ⚠️（根目录仍无 SPDX） |
| 写 MCP Server（TS） | `anthropics/skills` 的 `mcp-builder`（含 SDK v2 指南）+ 官方 servers；实践参考 `repomix` v1.19.0 已迁 SDK v2 | 分目录核对 ⚠️ |
| 安装前扫描第三方 skill | `NVIDIA/SkillSpector`（v2.13.9；可跟官方 MCP Registry 稳定 API，并支持本地 OSV 快照） | Apache-2.0 ✅ |
| 文档→Skill 生成 | `Skill_Seekers`（正式版仍为 **v3.11.0**；本窗口修复原生 Anthropic temperature） | MIT ✅ |
| Skills → 任意 MCP Client | `skilljack-mcp` / `Open-ClaudeSkill` / `skillsmcp`；亦可对照 Context7 4.9.6 的 skills extension 落地 | MIT / Apache ✅ |
| 编码 Agent 默认三件套 | Context7（**@upstash/context7-mcp@4.9.6**）+ GitHub MCP（**v2.3.0**，主分支已有 PR auto-merge 工具）+ Playwright MCP（**v0.0.86**） | MIT / MIT / Apache ✅ |
| 浏览器 Agent | browser-use **1.0.11** 或 Playwright MCP v0.0.86；调试可叠加 Chrome DevTools MCP **v1.15.0** | MIT / Apache ✅ |
| 仓库级上下文打包 | repomix `--mcp`（v1.19.0 起 SDK v2；本窗口将 tar 升至 v8） | MIT ✅ |
| 官方参考 Server | 先升级到 **v2.7.0** 对应包版本（32 条安全修复） | 分目录核对 ⚠️ |
| 云厂商 MCP 起步 | `awslabs/mcp`；数据库场景可对照 `googleapis/mcp-toolbox` | Apache-2.0 ✅ |
| Skills 选型索引 | `VoltAgent/awesome-agent-skills` | MIT ✅ |

### 最小 MCP 配置示例（示意）

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"],
      "env": { "CONTEXT7_API_KEY": "YOUR_KEY_OR_OMIT" }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_TOKEN" }
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@0.0.86"]
    },
    "skilljack": {
      "command": "npx",
      "args": ["-y", "@skilljack/mcp", "/path/to/skills"]
    }
  }
}
```

> 使用官方参考 Server（filesystem / git / memory / fetch / time / everything / sequential-thinking）时，请按 v2.7.0 发布说明升级到已修复版本：`mcp-server-git`、`mcp-server-fetch` 与 `mcp-server-time` 用 **2026.12.5**，memory 用 **2.2.3**，filesystem 用 **2.4.2**，everything 用 **2.4.1**，sequential-thinking 用 **2.2.1**。若仍停留在日期版本或旧 semver，需显式安装上述版本。memory 升级后，若 `MEMORY_FILE_PATH` 所在目录不存在，读工具会报错而不再返回空图，请先创建目录或改路径。

---

## 数据与方法

1. **检索**：cursor-github `search_repositories`（`topic:claude-skills stars:>200`、`topic:agent-skills stars:>500`、`topic:mcp-server stars:>2000`、`mcp server pushed:>2026-11-30 stars:>3000`、`topic:mcp stars:>8000`，以及已知候选仓名）+ 对 W49 主榜/附录与候选仓逐一 `get_repository` 核实 `stargazers_count`、`license.spdx_id`、`pushed_at`；部分仓辅以 `get_release_by_tag` / `list_releases` / `list_commits`（窗口起点约 2026-11-30T01:30:00Z，即上期调研时刻之后）。  
2. **本机 `gh`**：box 上 `gh` 未鉴权；调研走 MCP 鉴权账户（gaojiang818）。推送见仓库 commit。  
3. **时间**：API 的 `pushed_at` / `published_at` / commit 时间为 UTC，文中已换算为 **Asia/Shanghai**。  
4. **不做的事**：不伪造 star；不对未开源/混合许可部分做「可自由二次开发」承诺；不对疑似刷星的病毒式 Skill 包机械入榜。不改写或关闭仍未合并的 W45 / W47 / W48 / W49 PR。

---

## 下期预告

- 继续跟踪 Agent Skills 在 **AAIF / LF Projects** 治理下的规范修订（规范仓已连续三周无新提交），以及更多 Server 对 MCP **Skills Extension** 的发版（本周 Context7 4.9.2–4.9.6 补齐 team skill 上报、`SKILL.md` 加载计数，以及 stdio / 自托管 instructions）  
- `repomix` 等对 **MCP TS SDK v2** 的迁移是否带动更多 Server 跟进；对照 `mcp-builder` 指南  
- SkillSpector 与规范仓的星差（现约 1,057）及 2.13.9 之后的发版节奏；官方参考 Server 升级到 v2.7.0 后的后续公告  
- 观察 Chrome DevTools MCP 是否继续逼近 Context7（星差约 4,636）；`oraios/serena` 仅在许可表述更清晰、或主应用改为宽松许可后再评估入榜  
- 对病毒式 Skill 仓保持旁观：只记备忘，不进主榜，除非出现标准/协议层贡献

---

*第 7 期完 · 2026-W50*
