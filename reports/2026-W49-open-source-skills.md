# 开源 AI Agent Skills / MCP 周报 · 第 6 期（2026-W49）

> **周期**：2026-11-29 → 2026-12-05（ISO 周次 W49）  
> **时区**：Asia/Shanghai（UTC+8）  
> **调研日**：2026-11-30  
> **范围**：完全开源、可二次开发（优先 MIT / Apache-2.0 / BSD）；覆盖 Agent Skills 标准与生态、Skills↔MCP 桥接、热门 MCP Server  
> **Star 来源**：cursor-github `get_repository` / `search_repositories`（连接账户 gaojiang818）于 **2026-11-30** 拉取；文中标注为「已核实」。  
> **相对上期**：对比 [`reports/2026-W48-open-source-skills.md`](./2026-W48-open-source-skills.md)（调研日 2026-11-23）已核实 Stars。  
> **出刊说明**：W45、W47、W48 的 PR 仍未合入 main；本期从 W48 分支续写为第 6 期。Δ 为约 **7 日**短窗。

---

## 本期速览

| 信号 | 内容 |
|------|------|
| 相对 W48 | 主榜前 10 名次未变；**#11 / #12 对调**：`NVIDIA/SkillSpector`（**28,208**）首次超过规范仓 `agentskills/agentskills`（**27,758**），领先 **450** 星。合计约 **+7,726 stars**（约 7 日短窗）。`anthropics/skills`（**+3,334**）领涨；`ChromeDevTools/chrome-devtools-mcp`（**+988**）与 SkillSpector（**+902**）次之 |
| 标准 / 协议层 | 规范仓 `agentskills/agentskills` 本窗口仍**无新推送**（最近推送仍约 **2026-11-05 03:47 Asia/Shanghai**）。周边继续按 MCP skills extension 出货：`upstash/context7` **@upstash/context7-mcp@4.9.0** 起，托管 HTTP 服务可经该扩展下发 teamspace 已安装的 Agent Skills（与内置 context7-mcp skill 并列）；`firecrawl/firecrawl-mcp-server` 主分支合入 PR [#740](https://github.com/firecrawl/firecrawl-mcp-server/pull/740)，经同一扩展提供 Agent Skills。GitHub MCP 在上期 v2.2.0 之后于本窗口发布 **v2.3.0** |
| 安全 | 官方参考合集 `modelcontextprotocol/servers` 发布 **v2.6.0**（约 **2026-11-27 17:51 Asia/Shanghai**）：再修复三个 Server 上的**八个漏洞**，并补完 v2.5.0 留下的两处收尾。请将 `mcp-server-git`、`mcp-server-fetch` 升至 **2026.11.27**，`@modelcontextprotocol/server-memory` 升至 **2.2.2**；Windows 上将 `@modelcontextprotocol/server-filesystem` 升至 **2.4.1**。日期版本的 memory / filesystem 包需**显式**安装上述 semver（包管理器不会把 2.x 排在 2025.x/2026.x 之上） |
| 活跃推送（W48 调研日之后） | `browser-use/browser-use`（**1.0.9**）、`ChromeDevTools/chrome-devtools-mcp`（**v1.14.0** 及随后的 sessionId / idleTimeout / Codex 插件）、`github/github-mcp-server`（**v2.3.0**）、`modelcontextprotocol/servers`（**v2.6.0**）、`upstash/context7`（**@upstash/context7-mcp@4.9.1** / `ctx7@0.13.1`）、`NVIDIA/SkillSpector`（**v2.13.7** 及后续扫描修复）、`yamadashy/repomix`（Secretlint v14）、`DeusData/codebase-memory-mcp`、`punkpeye/awesome-mcp-servers`、`yusufkaraaslan/Skill_Seekers`（**v3.11.0**）、`obsidianmd/obsidian-skills`（**1.2.3**）、`mobile-next/mobile-mcp`（**1.0.20**）等。`anthropics/skills` 与 `microsoft/playwright-mcp` 默认分支本窗口无新提交 |
| 新晋入主榜？ | **无**。检索仍大量涌入高星单仓 Skill / Agent harness / 垂直 skill 包。`oraios/serena`（**31,825**）已超过主榜 #10–#12，许可口径不变，暂不入榜。`obsidianmd/obsidian-skills`（**55,046**，短窗 **+1,589**）仍为垂直 skill 包；若按星数可排在 Chrome DevTools MCP 与 DeusData 之间，口径不变故不入主榜 |
| 二次开发注意 | 仓库级无 SPDX 的情况未变（`anthropics/skills`、`modelcontextprotocol/servers`）；Serena 组合分发实质走 GPL-3.0-or-later。使用官方参考 Server 的请优先升级到 v2.6.0 对应包版本。Windows 上 filesystem 在目录读取期间「先改再改回」的交换仍可能漏检 |

### 相对 W48 · Stars 差异表（已核实）

| 项目 | W48 | W49 | Δ |
|------|-----|-----|---|
| anthropics/skills | 199,012 | **202,346** | +3,334 |
| browser-use/browser-use | 121,773 | **122,353** | +580 |
| punkpeye/awesome-mcp-servers | 98,396 | **98,655** | +259 |
| modelcontextprotocol/servers | 92,168 | **92,354** | +186 |
| upstash/context7 | 65,294 | **65,657** | +363 |
| ChromeDevTools/chrome-devtools-mcp | 58,845 | **59,833** | +988 |
| DeusData/codebase-memory-mcp | 49,044 | **49,335** | +291 |
| microsoft/playwright-mcp | 40,018 | **40,313** | +295 |
| github/github-mcp-server | 34,673 | **34,850** | +177 |
| yamadashy/repomix | 29,387 | **29,512** | +125 |
| NVIDIA/SkillSpector | 27,306 | **28,208** | +902 |
| agentskills/agentskills | 27,532 | **27,758** | +226 |

> 说明：W48→W49 调研间隔约 7 天；Δ 为短窗变化，不作趋势外推。主榜按已核实 Stars 排序，故 SkillSpector 升至 #11、规范仓降至 #12。Chrome DevTools MCP 与 Context7 的星差由上期约 6,449 收至约 **5,824**。

---

## 精选清单（按已核实 Stars 降序，共 12）

### 1. anthropics/skills

| 字段 | 内容 |
|------|------|
| **一句话** | Anthropic 官方示范 Agent Skills 合集（`SKILL.md` + 脚本/资源），是学习 Skills 形态的第一站 |
| **Stars** | **202,346**（已核实） |
| **许可证** | **仓库级无统一 SPDX**（根目录仍无 `LICENSE`）；各 skill 目录多为 **Apache-2.0**（含已改开源的 Office skill）。二次开发请继续分目录核对 LICENSE |
| **最新更新亮点** | 本窗口**无新提交**。最近推送仍约 **2026-11-16 22:22 Asia/Shanghai**（上期已报的 Office skill 脚本修复）。短窗星数仍 **+3,334**，增长与代码活跃度不同步，属既有热度延续 |
| **仓库** | https://github.com/anthropics/skills |

### 2. browser-use/browser-use

| 字段 | 内容 |
|------|------|
| **一句话** | 开源 Python AI 浏览器 Agent 库，并提供本地 stdio MCP（`browser-use --mcp`）与云端 MCP 端点 |
| **Stars** | **122,353**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新发布 **1.0.9**（约 **2026-11-27 06:45 Asia/Shanghai**）：新增 `rotate_proxy(country=None)`，同一云端浏览器可更换出口 IP 并保留标签/Cookie/登录；无 API Key 也可走浏览器自身连接，API 仅作回退；仅在 IP 被拦截时引导 Agent 调用，且同一站点最多一次；对只服务单一国家的站点会提示使用对应出口。官方称在 11 个会拦截云浏览器的站点上，通过率由 48% 升至 62%（PR [#6540](https://github.com/browser-use/browser-use/pull/6540)）。Claude prompt cache 现覆盖 OpenRouter、Bedrock 与 `ChatOpenAI(base_url=OpenRouter)` 全路由（PR [#6546](https://github.com/browser-use/browser-use/pull/6546)）。仓库最近推送约 **2026-11-30 09:19 Asia/Shanghai**（发布后还有依赖与 CI 更新，未见更新的正式版标签） |
| **仓库** | https://github.com/browser-use/browser-use |

### 3. punkpeye/awesome-mcp-servers

| 字段 | 内容 |
|------|------|
| **一句话** | 社区最大 MCP Server 精选目录（按类别收录），二次开发前的「选型索引」 |
| **Stars** | **98,655**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最近推送约 **2026-11-29 13:48 Asia/Shanghai**；本窗口继续收录社区 Server（如 TraderMarketCap、以及 11-27 一批网关/垂直 Server 合入） |
| **仓库** | https://github.com/punkpeye/awesome-mcp-servers |

### 4. modelcontextprotocol/servers

| 字段 | 内容 |
|------|------|
| **一句话** | MCP 官方参考 Server 合集（文件系统、Git、记忆、顺序思考等参考实现） |
| **Stars** | **92,354**（已核实） |
| **许可证** | GitHub 显示 **NOASSERTION**；文档称**新贡献 Apache-2.0**，存量部分仍为 **MIT**——分目录核对 LICENSE |
| **最新更新亮点** | 最新发布 **v2.6.0**（约 **2026-11-27 17:51 Asia/Shanghai**）。git（升至 **2026.11.27**）：清空仓库级 Git LFS 可执行配置并跳过 smudge（[GHSA-6663-fm5v-gqm5](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-6663-fm5v-gqm5)）；拒绝 `.git` 指向其他仓库的 root（[GHSA-3whj-m8jj-x97q](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3whj-m8jj-x97q)）；`git_remote` 凭据不再经构造的 remote 名/URL 泄露（[GHSA-wvv2-676g-r57j](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wvv2-676g-r57j)）；`repo_path` / `--repository` 不再做环境变量展开（[GHSA-f33v-89w7-f9vc](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-f33v-89w7-f9vc)）；带 `--repository` 时不再读取可被改写的 `alternates`（[GHSA-5pwg-5xfw-x322](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-5pwg-5xfw-x322)）；拒绝会覆盖被忽略本地文件（如 `.env`）的 merge（[GHSA-qf89-h82f-h5r5](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-qf89-h82f-h5r5)）；并在写工作树后重复 `--repository` 检查，补完 v2.5.0 的 [GHSA-9vjp-x34c-xg6v](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-9vjp-x34c-xg6v)。memory **2.2.2**：保存图时不再经临时路径把权限打到目录外文件（[GHSA-48j5-hj63-c82c](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-48j5-hj63-c82c)）。fetch **2026.11.27**：robots.txt 也匹配反斜杠与 path-parameter 写法（[GHSA-g7v6-hfx3-8rv6](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-g7v6-hfx3-8rv6)，补完 [GHSA-3rxj-6jhw-qfv7](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3rxj-6jhw-qfv7)）。Windows filesystem **2.4.1**：列出目录前后复核路径，收窄 [GHSA-rq2p-q7c4-6g27](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rq2p-q7c4-6g27) 留下的窗口；**读取过程中改完再改回的交换在 Windows 上仍可能漏检**。仓库最近推送约 **2026-11-27 18:34 Asia/Shanghai** |
| **仓库** | https://github.com/modelcontextprotocol/servers |

### 5. upstash/context7

| 字段 | 内容 |
|------|------|
| **一句话** | 为编码 Agent 拉取**版本锚定**的库文档与示例；同时支持 **MCP** 与 **CLI + Skills** 两种接入 |
| **Stars** | **65,657**（已核实） |
| **许可证** | **MIT**（注意：本仓库主要是 MCP/CLI 客户端侧；爬取与后端为私有） |
| **最新更新亮点** | 仓库最近推送约 **2026-11-29 04:11 Asia/Shanghai**。包版本可见 `@upstash/context7-mcp@4.9.1`（约 **2026-11-27 16:36 Asia/Shanghai**）与 `ctx7@0.13.1`（约 **2026-11-26 23:39 Asia/Shanghai**）。**4.9.0** 起，托管 HTTP 服务可经 MCP skills extension 下发 Context7 控制台里 teamspace 已安装的 Agent Skills（与内置 context7-mcp skill 并列）；**4.9.1** 用 `X-Context7-Snapshot-Version` 头让无变化的轮询跳过重复下载。`ctx7@0.13.0` 把库版本正式写成 `query-docs` 的独立 `version` 入参 / `ctx7 docs --tag`（上期已预告的行为现已发版），并增加 `--vscode-insiders`、修 setup 在 teamspace 拒绝 API Key 时回退 OAuth，以及剥离众包内容中的终端控制字符（防 ANSI/OSC 注入）。随后文档补充「Skills over MCP」、代码工具在索引构建期间返回 MCP task、以及 `query-docs` 的 version 入参说明 |
| **仓库** | https://github.com/upstash/context7 |

### 6. ChromeDevTools/chrome-devtools-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 官方 Chrome DevTools MCP：让 Agent 控制/检视真实 Chrome（调试、性能、自动化） |
| **Stars** | **59,833**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版 **v1.14.0**（约 **2026-11-24 22:59 Asia/Shanghai**）：新增 `inspect-in-devtools` skill 与 Claude 插件命令、`--backgroundNewPages`、网络 mock 的 abort / allow-origin、Service Worker 的网络请求与控制台消息、`get_css_styles` 的计算样式与自定义变量内联解析、工具运行期间页面抛出的错误列表，以及透明截图。发布后主分支持续迭代：`--sessionId` / `CHROME_DEVTOOLS_SESSION_ID`、`--idleTimeout`（空闲后停止 CLI daemon 或关闭/断开浏览器）、Codex 插件清单与 agents plugin marketplace、`get_devtools_comments` 的 `includeTransmitted`，以及默认监视 DevTools 评论、收紧 CLI 参数与 daemon 运行时校验等。仓库最近推送约 **2026-11-30 03:01 Asia/Shanghai**。短窗星数 **+988** |
| **仓库** | https://github.com/ChromeDevTools/chrome-devtools-mcp |
### 7. DeusData/codebase-memory-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 本地代码智能图：把代码/文档/基础设施连成持久图，经 MCP 暴露给 Agent，并支持变更感知测试选择 |
| **Stars** | **49,335**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v0.12.1**（2026-10）。本窗口持续迭代（抽取后合并、并行管道与 FastAPI Depends、Cypher 正则、CFML 模板、Terragrunt stacks、VB.NET 结构抽取、架构投影中的非法 UTF-8 等）。仓库最近推送约 **2026-11-29 13:14 Asia/Shanghai** |
| **仓库** | https://github.com/DeusData/codebase-memory-mcp |

### 8. microsoft/playwright-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | Microsoft 官方 Playwright MCP：浏览器导航、点击、填表、截图等——社区高频「默认安装」之一 |
| **Stars** | **40,313**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版仍为 **v0.0.86**（上期已报）。本窗口**默认分支无新提交**（最近提交仍约 **2026-11-19 02:49 Asia/Shanghai**）。仓库 `pushed_at` 约 **2026-11-28 06:43 Asia/Shanghai**，可能来自非默认分支或其他引用，不以之当作 main 更新 |
| **仓库** | https://github.com/microsoft/playwright-mcp |

### 9. github/github-mcp-server

| 字段 | 内容 |
|------|------|
| **一句话** | GitHub 官方 MCP：Issues / PRs / Actions / 代码搜索等仓库操作一站接入 Agent |
| **Stars** | **34,850**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新发布 **v2.3.0**（约 **2026-11-24 23:31 Asia/Shanghai**）：新增 Dependabot / code scanning / secret scanning 告警的更新工具，以及实验性的 pull request artifact 工具；`list_global_security_advisories` 支持 Swift ecosystem。发布后主分支又合入 `list_code_quality_findings`（code_quality toolset，PR [#3564](https://github.com/github/github-mcp-server/pull/3564)）。仓库最近推送约 **2026-11-27 21:10 Asia/Shanghai** |
| **仓库** | https://github.com/github/github-mcp-server |

### 10. yamadashy/repomix

| 字段 | 内容 |
|------|------|
| **一句话** | 把整个仓库打包成对 LLM 友好的单个文件，并提供 `--mcp` 接入 |
| **Stars** | **29,512**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v1.19.0**（MCP 已迁 TS SDK v2，此前已报）。本窗口将 Secretlint 升级到 v14 并改用其内置 recommend preset；其余多为依赖更新。仓库最近推送约 **2026-11-29 21:29 Asia/Shanghai** |
| **仓库** | https://github.com/yamadashy/repomix |

### 11. NVIDIA/SkillSpector

| 字段 | 内容 |
|------|------|
| **一句话** | Agent Skills 安全扫描器：安装前检测恶意模式、提示注入、数据外泄与供应链风险（支持 Claude Code / Codex / MCP skills） |
| **Stars** | **28,208**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版 **v2.13.7**（约 **2026-11-24 13:58 Asia/Shanghai**）：把上期主分支已出现的能力一并发版——对接官方 MCP Registry 稳定 API、扫描 Poetry/PDM/Hatch/uv 的 `pyproject.toml`、基线生成支持 `--yara-rules-dir`、MiniMax 区域供应商、MCP 调用可 `include_report=false` 等；并加强多语言命令边界、把宿主 Git 模板排除在 URL 扫描之外、RP3 指向清单版本字段、MCP tool-poisoning 标注 MITRE ATLAS `AML.T0110`。发布后主分支继续修复：多报告 CLI 输出、离线 OSV 快照、把 `.whl` 视为 ZIP 容器、报告会关闭 Agent 沙箱的捆绑设置、以及 Ruby/Go HTTP 客户端上传等。仓库最近推送约 **2026-11-29 20:22 Asia/Shanghai**。短窗星数 **+902**，首次超过规范仓 |
| **仓库** | https://github.com/NVIDIA/SkillSpector · 文档 https://docs.nvidia.com/skills/scanning-agent-skills |

### 12. agentskills/agentskills

| 字段 | 内容 |
|------|------|
| **一句话** | **Agent Skills 开放标准**（规范 + 文档）：`SKILL.md` 格式、渐进披露、跨产品互操作的「规范源」 |
| **Stars** | **27,758**（已核实） |
| **许可证** | **Apache-2.0**（代码与规范）；文档 **CC-BY-4.0**（不含规范） |
| **最新更新亮点** | 本窗口仍**无新提交**。最近推送仍约 **2026-11-05 03:47 Asia/Shanghai**。规范本身未改，但周边实现继续按 MCP skills extension 出货（Context7 4.9.x 的 teamspace Skills、Firecrawl 主分支 #740 等）。短窗 **+226**，星数已被 SkillSpector 反超 |
| **仓库** | https://github.com/agentskills/agentskills · 站点 https://agentskills.io |
#### 附：同赛道小而美 / 桥接 / 本周关注（未进主榜）

| 项目 | Stars（已核实） | 许可证 | 备注 | 链接 |
|------|----------------|--------|------|------|
| obsidianmd/obsidian-skills | 55,046 | MIT | 仍为垂直 skill 包，不入主榜；短窗 **+1,589**。**1.2.2 / 1.2.3**（约 **2026-11-26**）：增加 Google Antigravity 插件清单，README 补充 Hermes / Muse / Kiro 等安装说明 | https://github.com/obsidianmd/obsidian-skills |
| VoltAgent/awesome-agent-skills | 37,648 | MIT | Skills 侧精选目录；Δ=+199；最近推送约 **2026-11-29 20:06 Asia/Shanghai**（上期停留在 11-16，本窗口恢复更新） | https://github.com/VoltAgent/awesome-agent-skills |
| oraios/serena | 31,825 | 分组件：SolidLSP **MIT**，应用 **GPL-3.0-or-later**（组合分发走 GPL；GitHub SPDX=NOASSERTION） | 星数已超主榜 #10–#12；Δ=+211。本窗口有系统提示、手册加载与 TypeScript 引用搜索修复；最新正式版仍为 v2.1.0；许可口径不变，暂不入榜 | https://github.com/oraios/serena |
| yusufkaraaslan/Skill_Seekers | 15,389 | MIT | 文档站/GitHub/PDF → Claude Skill；Δ=+31。本窗口发布 **v3.11.0**（约 **2026-11-27 19:35 Asia/Shanghai**）：OpenAI 上传改为返回 Responses API 的 vector store ID；可选 MiniMax-M3.1-Flash 与 Requesty 适配器；并修 PDF 代码换行、本地 Codex enhancement 等（含上期已见的 #489–#491 方向） | https://github.com/yusufkaraaslan/Skill_Seekers |
| mcp-use/mcp-use | 11,017 | MIT | 全栈 MCP 框架；Δ=+13；可见正式版 **2.12.10**（约 **2026-11-25 09:11 Asia/Shanghai**，上期尚为 canary） | https://github.com/mcp-use/mcp-use |
| mobile-next/mobile-mcp | 10,984 | Apache-2.0 | 移动端 MCP；Δ=+178；最新 **1.0.20**（约 **2026-11-24 22:32 Asia/Shanghai**）：标准 `DO_NOT_TRACK=1` 可关闭遥测；按真实父目录校验输出路径后再写入 | https://github.com/mobile-next/mobile-mcp |
| Ryze-AI-Adgent/open-seo-mcp-skills | 10,713 | MIT | SEO MCP + Skills（垂直场景）；Δ=+69；最近推送仍约 2026-10-27，星数增长与代码活跃度不同步，继续观察、不入主榜 | https://github.com/Ryze-AI-Adgent/open-seo-mcp-skills |
| awslabs/mcp | 9,972 | Apache-2.0 | AWS 官方开源 MCP Servers 合集；Δ=+32。GitHub Releases 最新标签仍为 **2026.11.20261119223057**（上期已报）；主分支于约 **2026-11-25 06:38 Asia/Shanghai** 有 `release/2026.11.20261124173806` 的包版本 bump。本窗口可见 EKS 路径校验、transform 凭据黑名单收紧、以及 billing 工具路由从 server instructions 迁到工具描述等 | https://github.com/awslabs/mcp |
| firecrawl/firecrawl-mcp-server | 7,951 | MIT | Firecrawl 官方爬取/搜索 MCP；Δ=+68。主分支于约 **2026-11-27 15:04 Asia/Shanghai** 有 `chore(release): 3.42.0`（PR [#752](https://github.com/firecrawl/firecrawl-mcp-server/pull/752)），并合入经 MCP skills extension 提供 Agent Skills（PR [#740](https://github.com/firecrawl/firecrawl-mcp-server/pull/740)）；GitHub Releases 页最新标签仍为 v3.36.1，请以包版本/主分支为准。最近推送约 **2026-11-30 07:00 Asia/Shanghai** | https://github.com/firecrawl/firecrawl-mcp-server |
| BrowserMCP/mcp | 7,430 | Apache-2.0 | 控制本机浏览器的 MCP；Δ=+28；最近推送仍约 2026-11-13 00:35 Asia/Shanghai | https://github.com/BrowserMCP/mcp |
| QianjieTech/Open-ClaudeSkill | 46 | Apache-2.0 | Skills→任意 MCP Client；最近推送停留在 2025-11，偏静 | https://github.com/QianjieTech/Open-ClaudeSkill |
| aviddiviner/skillsmcp | 27 | MIT | Skills MCP 暴露；最近推送约 2026-04-08，偏静 | https://github.com/aviddiviner/skillsmcp |
| olaservo/skilljack-mcp | 22 | MIT | Skills↔MCP 桥；最新正式版仍为 **0.15.2**；仓库 `pushed_at` 约 **2026-11-29 07:43 Asia/Shanghai**，默认分支在本窗口未见新提交 | https://github.com/olaservo/skilljack-mcp |
| sohutv/agent-skills-mcp | 11 | Apache-2.0 | 规范对齐的 Skills MCP；仍偏静 | https://github.com/sohutv/agent-skills-mcp |

> **星数异常备忘（已核实但不入榜）**：本周检索仍可见大量高星单仓 Skill / harness / 垂直包，例如 `thedotmack/claude-mem`（**120,666**，Apache-2.0）、`paperclipai/paperclip`（**118,213**，MIT，open issues 约 6,885）、`tt-a1i/archify`（**101,459**，Apache-2.0）、`Egonex-AI/Understand-Anything`（**94,917**，MIT）。更宽泛的 `topic:agent-skills` 还出现星数异常偏高的条目（如 `morluto/rea` **483,367** 星等）。它们超出本刊「基础设施 / 标准 / MCP Server / Skills↔MCP 桥接」主榜口径；部分增长曲线与 issue 体量仍需警惕刷星。后续仅当其沉淀为清晰的 Skills 标准基建 / MCP 桥 / 官方级 Server 时再评估。

> 检索备忘：`topic:claude-skills` / `topic:agent-skills` 与宽泛关键词会混入垂直 skill 商店、营销 skill 包与 awesome 列表；本刊只保留可二次开发的 Skills/MCP 相关仓，并逐仓 `get_repository` 核实 Stars 与许可证。
---

## Top 3 Demo 说明

> 对应榜单 **#1 / #2 / #5**（#3/#4 为目录/合集，交互 demo 价值较低；改用同属「单仓产品」且热度极高的 Context7）。  
> Top3 与 W48 相同，故**更新既有静态页 footer 为 W49**并微调星数与版本文案：`demos/demo-01-agent-skills.html`、`demo-02-browser-use.html`、`demo-03-context7.html`。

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

**二次开发要点**：实现「目录扫描 → 元数据索引 → 按需读全文」三层即可兼容 Claude Code / Cursor 等；不要在 initialize 时把所有 `SKILL.md` 塞进 system prompt。安装第三方 skill 前可先过 SkillSpector（现为 v2.13.7，并可跟官方 MCP Registry 稳定 API）。规范仓连续两周无新提交；GitHub MCP、Context7 4.9.x 与 Firecrawl 主分支已按 MCP skills extension 出货，可对照实现。Office skill 仍以目录内 `LICENSE.txt` 为准。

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

**二次开发要点**：本地用 `uvx --from 'browser-use[cli]' browser-use --mcp`；云端走带 API Key 的 HTTP MCP。MCP 负责「手」，Skills 可另附「怎么测登录流」等规程。本周可对照 browser-use **1.0.9**（`rotate_proxy`、Claude 全路由 prompt cache）。Playwright MCP 仍为 **v0.0.86**，默认分支本窗口无新提交。Chrome DevTools MCP 已发 **v1.14.0**，并增加 `--sessionId` / `--idleTimeout`。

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

**二次开发要点**：先 `resolve-library-id` 再 `query-docs`；**库版本为独立入参**（`query-docs` 的 `version` / `ctx7 docs --tag`），不要再指望 `resolve-library-id` 返回版本列表。`@upstash/context7-mcp@4.9.0+` 还会经 MCP skills extension 下发 teamspace 已安装的 Skills（与内置 context7-mcp skill 并列），可与「写 Next.js 时必须先查 Context7」一类 Host skill 组合。配置里未展开的 `${CONTEXT7_API_KEY}` 仍会被当作无 Key；实验性工具需显式打开。

---

## 二次开发速查

| 目标 | 建议起点 | 许可证友好度 |
|------|----------|--------------|
| 实现 / 扩展 Skills 规范 | `agentskills/agentskills`（AAIF / LF Projects 系列项目；连续两周规范仓无新提交） | Apache-2.0 ✅ |
| 抄示范 skill（含文档编辑类） | `anthropics/skills` 各目录（Office skill 为 Apache-2.0；本窗口官方仓无新提交） | 分目录核对 ⚠️（根目录仍无 SPDX） |
| 写 MCP Server（TS） | `anthropics/skills` 的 `mcp-builder`（含 SDK v2 指南）+ 官方 servers；实践参考 `repomix` v1.19.0 已迁 SDK v2 | 分目录核对 ⚠️ |
| 安装前扫描第三方 skill | `NVIDIA/SkillSpector`（v2.13.7+；可跟官方 MCP Registry 稳定 API） | Apache-2.0 ✅ |
| 文档→Skill 生成 | `Skill_Seekers`（本窗口 **v3.11.0**：OpenAI vector store / Requesty / PDF 换行修复） | MIT ✅ |
| Skills → 任意 MCP Client | `skilljack-mcp` / `Open-ClaudeSkill` / `skillsmcp`；亦可对照 GitHub MCP、Context7 4.9.x 与 Firecrawl 主分支的 skills extension 落地 | MIT / Apache ✅ |
| 编码 Agent 默认三件套 | Context7（**@upstash/context7-mcp@4.9.1**）+ GitHub MCP（**v2.3.0**）+ Playwright MCP（**v0.0.86**） | MIT / MIT / Apache ✅ |
| 浏览器 Agent | browser-use **1.0.9** 或 Playwright MCP v0.0.86；调试可叠加 Chrome DevTools MCP **v1.14.0** | MIT / Apache ✅ |
| 仓库级上下文打包 | repomix `--mcp`（v1.19.0 起 SDK v2） | MIT ✅ |
| 官方参考 Server | 先升级到 **v2.6.0** 对应包版本（安全修复） | 分目录核对 ⚠️ |
| 云厂商 MCP 起步 | `awslabs/mcp` | Apache-2.0 ✅ |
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

> 使用官方参考 Server（filesystem / git / memory / fetch）时，请按 v2.6.0 发布说明升级到已修复版本：`mcp-server-git` 与 `mcp-server-fetch` 用 **2026.11.27**，memory 用 **2.2.2**，Windows 上 filesystem 用 **2.4.1**。若仍停留在日期版本，需显式安装 `@modelcontextprotocol/server-memory@2.2.2` 或 `@modelcontextprotocol/server-filesystem@2.4.1`。

---

## 数据与方法

1. **检索**：cursor-github `search_repositories`（`topic:claude-skills stars:>200`、`topic:agent-skills stars:>500`、`topic:mcp-server stars:>2000`、`mcp server pushed:>2026-11-23 stars:>3000`、`topic:mcp stars:>8000`，以及已知候选仓名）+ 对 W48 主榜/附录与候选仓逐一 `get_repository` 核实 `stargazers_count`、`license.spdx_id`、`pushed_at`；部分仓辅以 `get_release_by_tag` / `list_releases` / `list_commits`（窗口起点约 2026-11-23T01:20:00Z，即上期调研时刻之后）。  
2. **本机 `gh`**：box 上 `gh` 未鉴权；调研走 MCP 鉴权账户（gaojiang818）。推送见仓库 commit。  
3. **时间**：API 的 `pushed_at` / `published_at` / commit 时间为 UTC，文中已换算为 **Asia/Shanghai**。  
4. **不做的事**：不伪造 star；不对未开源/混合许可部分做「可自由二次开发」承诺；不对疑似刷星的病毒式 Skill 包机械入榜。不改写或关闭仍未合并的 W45 / W47 / W48 PR。

---

## 下期预告

- 继续跟踪 Agent Skills 在 **AAIF / LF Projects** 治理下的规范修订（规范仓已连续两周无新提交），以及更多 Server 对 MCP **Skills Extension** 的发版（本周 Context7 4.9.x 下发 teamspace Skills，Firecrawl 主分支亦已落地）  
- `repomix` 等对 **MCP TS SDK v2** 的迁移是否带动更多 Server 跟进；对照 `mcp-builder` 指南  
- SkillSpector 越过规范仓之后的星数与发版节奏，以及自定义 YARA 基线、官方 MCP Registry 稳定 API 与桥接工具（Skilljack 等）的组合用法  
- 观察 Chrome DevTools MCP 是否继续逼近 Context7（星差约 5,824）；`oraios/serena` 仅在许可表述更清晰、或主应用改为宽松许可后再评估入榜  
- 对病毒式 Skill 仓保持旁观：只记备忘，不进主榜，除非出现标准/协议层贡献

---

*第 6 期完 · 2026-W49*
