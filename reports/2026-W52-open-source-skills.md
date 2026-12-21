# 开源 AI Agent Skills / MCP 周报 · 第 9 期（2026-W52）

> **周期**：2026-12-21 → 2026-12-27（ISO 周次 W52）  
> **时区**：Asia/Shanghai（UTC+8）  
> **调研日**：2026-12-21  
> **范围**：完全开源、可二次开发（优先 MIT / Apache-2.0 / BSD）；覆盖 Agent Skills 标准与生态、Skills↔MCP 桥接、热门 MCP Server  
> **Star 来源**：cursor-github `get_repository` / `search_repositories`（连接账户 gaojiang818）于 **2026-12-21** 拉取；文中标注为「已核实」。  
> **相对上期**：对比 [`reports/2026-W51-open-source-skills.md`](./2026-W51-open-source-skills.md)（调研日 2026-12-14）已核实 Stars。  
> **出刊说明**：W45、W47、W48、W49、W50、W51 的 PR 仍未合入 main；本期从 W51 分支（`9d7473efe8a25177171e9ec10fb29b0dabbdb0d2`）续写为第 9 期。Δ 为约 **7 日**短窗。

---

## 本期速览

| 信号 | 内容 |
|------|------|
| 相对 W51 | 主榜前 12 合计约 **+5,898 stars**（约 7 日短窗）。**名次出现交换**：`NVIDIA/SkillSpector`（**30,140**★，+498）反超 `yamadashy/repomix`（**30,042**★，+155）升至 **#10**，`repomix` 退居 **#11**（领先 98★），两者均在本窗双双突破 3 万星。`anthropics/skills`（**210,260**★，+2,484）突破 21 万星继续领涨；`DeusData/codebase-memory-mcp`（**50,210**★，+225）突破 5 万星。Chrome DevTools MCP（64,012★）与 Context7（66,742★）的星差由上期 2,794 微收至 **2,730**；SkillSpector 对规范仓 `agentskills/agentskills`（28,306★）的领先由 1,522 扩至 **1,834** |
| 标准 / 协议层 | 规范仓 `agentskills/agentskills` 已连续 **5 周**无新推送（最近推送仍为 **2026-11-05 03:47 Asia/Shanghai**）。官方示范仓 `anthropics/skills` 默认分支本窗口仍无新提交（`pushed_at` 约 **2026-12-18 05:38 Asia/Shanghai**，非默认分支活动）。MCP TypeScript SDK（`modelcontextprotocol/typescript-sdk`，**13,957**★）发布 **v2.6.0**（约 **2026-12-18 03:00 Asia/Shanghai**）：新增 3 项实验性能力——**Events (SEP-3415)**（轮询/推送/webhook 订阅服务端事件，[#3209](https://github.com/modelcontextprotocol/typescript-sdk/pull/3209)）、**Tasks**（工具可返回由客户端轮询的任务，[#2782](https://github.com/modelcontextprotocol/typescript-sdk/pull/2782)）、**Skills**（改用 `extensions: [skills]` 提供 Skills，`attach()` 标记废弃，[#3066](https://github.com/modelcontextprotocol/typescript-sdk/pull/3066)）；发布后主分支合入异步扩展初始化等待修复（[#3370](https://github.com/modelcontextprotocol/typescript-sdk/pull/3370)）。Skills 扩展仓 `modelcontextprotocol/ext-skills`（**893**★，Apache-2.0）最新标签仍为预发布 **v0.1.0**（2026-11-20 22:27 Asia/Shanghai），但本窗口默认分支有实质文档更新：`docs(implementations): refresh rows and add 45 implementations (#186)`（约 2026-12-19，仓库最近推送 **2026-12-19 15:02 Asia/Shanghai**） |
| 安全 | 官方参考合集 `modelcontextprotocol/servers` 发布 **v2.9.0**（约 **2026-12-18 15:16 Asia/Shanghai**），一次性修复 2 个安全漏洞。`@modelcontextprotocol/server-filesystem` **2.5.0**（影响 ≤2.4.3）：`read_text_file` 的 `head`/`tail` 改为 64 KiB 分块单次扫描，时间复杂度由 $O(n^2)$ 降至 $O(n)$，防止超长行/无换行文件导致 100% CPU DoS（[GHSA-rppc-7pwm-qf4p](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p)）。官方提示：仍在日期版本（2025.x / 2026.x）的 npm 用户需显式执行 `npm install @modelcontextprotocol/server-filesystem@2.5.0`。`mcp-server-git` **2026.12.18**（影响 2026.11.4–2026.12.11）：`git_remote` 对非 URL 的 `<transport>::` 地址（如携带命令与 token 的 `ext::` remote）改为脱敏输出 `<transport>::<redacted>`，并对 scheme-relative 地址（`//user:token@host/...`）按 URL 脱敏（[GHSA-3vc8-qc33-7g2j](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j)）。生态多仓同步收紧安全边界：`awslabs/mcp`（healthomics 限制 stdio 本地文件路径、s3-tables 停止记录工具参数值）、`googleapis/mcp-toolbox`（v1.21.0 + 旧 HTTP API 拦截含敏感参数工具 [#4689](https://github.com/googleapis/mcp-toolbox/pull/4689)）、`mobile-next/mobile-mcp`（1.0.23 恒定时间比对 `MOBILEMCP_AUTH` token [#603](https://github.com/mobile-next/mobile-mcp/pull/603)）、`github/github-mcp-server`（主分支合入指派 Copilot 到 issue 前需审批 [#4163](https://github.com/github/github-mcp-server/pull/4163)） |
| 活跃推送（W51 调研日之后） | `modelcontextprotocol/servers`（**v2.9.0**）、`modelcontextprotocol/typescript-sdk`（**v2.6.0**）、`microsoft/playwright-mcp`（**v0.0.88**）、`ChromeDevTools/chrome-devtools-mcp`（**v1.17.0**）、`upstash/context7`（**mcpb-v4.9.15** / **@upstash/context7-mcp@4.9.15**）、`github/github-mcp-server`（**v2.4.1**）、`NVIDIA/SkillSpector`（**v2.14.0**）、`browser-use/browser-use`（主分支 **#6710**，正式版仍为 **1.0.12**）、`DeusData/codebase-memory-mcp`、`yamadashy/repomix`、`punkpeye/awesome-mcp-servers`、`obsidianmd/obsidian-skills`（**1.2.4**）、`mobile-next/mobile-mcp`（**1.0.23**）、`mcp-use/mcp-use`（**2.14.0**）、`awslabs/mcp`、`googleapis/mcp-toolbox`（**v1.21.0**）、`firecrawl/firecrawl-mcp-server`、`BrowserMCP/mcp`、`olaservo/skilljack-mcp`（**v0.16.0**）等。`agentskills/agentskills`、`anthropics/skills` 默认分支本窗口无新提交 |
| 新晋入主榜？ | **无**。检索中仍大量出现高星单仓 Skill / Agent harness / 工作流框架（如 `obra/superpowers`、`affaan-m/ECC`、`addyosmani/agent-skills` 等），继续沿用既有主榜收录口径（Skills 规范/生态基础设施 + 通用型开源 MCP Server）。`oraios/serena`（**32,406**★，+204）虽高于主榜 #10–#12，但组合分发仍走 GPL-3.0-or-later，继续留在观察清单。`obsidianmd/obsidian-skills`（**59,445**，短窗 **+841**）仍为垂直 skill 包 |
| 二次开发注意 | 仓库级无 SPDX 的情况未变（`anthropics/skills`、`modelcontextprotocol/servers`、`modelcontextprotocol/typescript-sdk`）。升级官方 filesystem Server 时，日期版本 npm 用户需显式安装 **2.5.0**。`mcp-server-git` **2026.12.18** 起，`git_remote` 会对 `ext::` 一类非 URL remote 与 scheme-relative 凭据做脱敏。SDK **v2.6.0** 起 Skills 改走 `extensions: [skills]`，`attach()` 已标记废弃。Chrome DevTools MCP 仓库 SPDX 现核对为 **BSD-3-Clause** |

### 相对 W51 · Stars 差异表（已核实）

| 项目 | W51 | W52 | Δ |
|------|-----|-----|---|
| anthropics/skills | 207,776 | **210,260** | +2,484 |
| browser-use/browser-use | 123,395 | **123,998** | +603 |
| punkpeye/awesome-mcp-servers | 99,146 | **99,413** | +267 |
| modelcontextprotocol/servers | 92,841 | **93,044** | +203 |
| upstash/context7 | 66,367 | **66,742** | +375 |
| ChromeDevTools/chrome-devtools-mcp | 63,573 | **64,012** | +439 |
| DeusData/codebase-memory-mcp | 49,985 | **50,210** | +225 |
| microsoft/playwright-mcp | 40,994 | **41,278** | +284 |
| github/github-mcp-server | 35,253 | **35,432** | +179 |
| NVIDIA/SkillSpector（↑1） | 29,642 | **30,140** | +498 |
| yamadashy/repomix（↓1） | 29,887 | **30,042** | +155 |
| agentskills/agentskills | 28,120 | **28,306** | +186 |

> 说明：W51→W52 调研间隔约 7 天；Δ 为短窗变化，不作趋势外推。主榜 #10 / #11 交换：SkillSpector 以 98★ 领先 repomix。Chrome DevTools MCP 与 Context7 的星差由上期 2,794 微收至 **2,730**。

---

## 精选清单（按已核实 Stars 降序，共 12）

### 1. anthropics/skills

| 字段 | 内容 |
|------|------|
| **一句话** | Anthropic 官方示范 Agent Skills 合集（`SKILL.md` + 脚本/资源），是学习 Skills 形态的第一站 |
| **Stars** | **210,260**（已核实） |
| **许可证** | **仓库级无统一 SPDX**（根目录仍无 `LICENSE`）；各 skill 目录多为 **Apache-2.0**（含已改开源的 Office skill）。二次开发请继续分目录核对 LICENSE |
| **最新更新亮点** | 默认分支本窗口**无新提交**。仓库 `pushed_at` 约 **2026-12-18 05:38 Asia/Shanghai**（非默认分支活动）。短窗 **+2,484**，突破 21 万星继续领涨 |
| **仓库** | https://github.com/anthropics/skills |

### 2. browser-use/browser-use

| 字段 | 内容 |
|------|------|
| **一句话** | 开源 Python AI 浏览器 Agent 库，并提供本地 stdio MCP（`browser-use --mcp`）与云端 MCP 端点 |
| **Stars** | **123,998**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **1.0.12**（2026-12-09 05:30 Asia/Shanghai）。本窗口主分支合入 **#6710**（`fix(agent): recover from transient HTTP 429s after SDK retries`，[#6710](https://github.com/browser-use/browser-use/pull/6710)）：限制初始 SDK 重试次数、在 Responses 流打开前及流失败/压缩期间将 429 瞬态重试控制在单次推理内，并在遇到嵌套配额错误时及时停止。最近推送 **2026-12-17 03:51 Asia/Shanghai** |
| **仓库** | https://github.com/browser-use/browser-use |

### 3. punkpeye/awesome-mcp-servers

| 字段 | 内容 |
|------|------|
| **一句话** | 社区最大 MCP Server 精选目录（按类别收录），二次开发前的「选型索引」 |
| **Stars** | **99,413**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 本窗口合入 9 次提交，继续收录社区 Server（如 Security 分类新增 `tomasztarlowski/mcpshield`、新增 `poolpro-mcp`、`Second Read`、`mcapitr-mcp` 等）。逼近 10 万星门槛。最近推送 **2026-12-17 05:59 Asia/Shanghai** |
| **仓库** | https://github.com/punkpeye/awesome-mcp-servers |

### 4. modelcontextprotocol/servers

| 字段 | 内容 |
|------|------|
| **一句话** | MCP 官方参考 Server 合集（文件系统、Git、记忆、顺序思考等参考实现） |
| **Stars** | **93,044**（已核实） |
| **许可证** | GitHub 显示 **NOASSERTION**；文档称**新贡献 Apache-2.0**，存量部分仍为 **MIT**——分目录核对 LICENSE。npm 包附带仓库根目录 LICENSE，不改变仓库级 SPDX |
| **最新更新亮点** | 最新发布 **v2.9.0**（2026-12-18 15:16 Asia/Shanghai），同步发布 7 个包：`@modelcontextprotocol/server-everything@2.5.0`、`@modelcontextprotocol/server-filesystem@2.5.0`、`@modelcontextprotocol/server-memory@2.2.4`、`@modelcontextprotocol/server-sequential-thinking@2.2.2`、`mcp-server-fetch@2026.12.18`、`mcp-server-git@2026.12.18`、`mcp-server-time@2026.12.18`。核心包含两项安全修复：[GHSA-rppc-7pwm-qf4p](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-rppc-7pwm-qf4p)（filesystem `read_text_file` 的 `head`/`tail` 改为 64 KiB 分块单次扫描，避免超长行把 CPU 打满）与 [GHSA-3vc8-qc33-7g2j](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3vc8-qc33-7g2j)（`git_remote` 对 `ext::` 一类非 URL remote 与 scheme-relative 凭据脱敏）。另有 `server-everything` 保持运行中请求的会话存活、非法参数返回 `-32602` 等修复。日期版本 npm 用户需显式安装 filesystem **2.5.0**。最近推送 **2026-12-20 15:23 Asia/Shanghai** |
| **仓库** | https://github.com/modelcontextprotocol/servers |

### 5. upstash/context7

| 字段 | 内容 |
|------|------|
| **一句话** | 为编码 Agent 拉取**版本锚定**的库文档与示例；同时支持 **MCP** 与 **CLI + Skills** 两种接入 |
| **Stars** | **66,742**（已核实） |
| **许可证** | **MIT**（注意：本仓库主要是 MCP/CLI 客户端侧；爬取与后端为私有） |
| **最新更新亮点** | 发布 **`mcpb-v4.9.15`** / `@upstash/context7-mcp@4.9.15`（2026-12-18 21:27 Asia/Shanghai）。本窗口密集迭代 MCP 搜索与源码读取能力：从实验性 MCP 目录移除 code navigation 工具（[#4262](https://github.com/upstash/context7/pull/4262)）、保留 MCP 搜索作用域并协调等价选择器（[#4247](https://github.com/upstash/context7/pull/4247)）、在 MCP grep 中暴露可选的 enclosing declarations（[#4246](https://github.com/upstash/context7/pull/4246)）、校验 MCP 源码选择器并保留读取续传（[#4245](https://github.com/upstash/context7/pull/4245)）、明确裸主版本号 `fromVersion` 指向该系列最新版（[#4263](https://github.com/upstash/context7/pull/4263)）。最近推送 **2026-12-21 05:22 Asia/Shanghai** |
| **仓库** | https://github.com/upstash/context7 |

### 6. ChromeDevTools/chrome-devtools-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 官方 Chrome DevTools MCP：让 Agent 控制/检视真实 Chrome（调试、性能、自动化） |
| **Stars** | **64,012**（已核实） |
| **许可证** | **BSD-3-Clause** |
| **最新更新亮点** | 发布 **v1.17.0**（`chrome-devtools-mcp-v1.17.0`，2026-12-17 23:50 Asia/Shanghai）：新增 `performance_analyze_custom_track` 工具；`screencast_start` 支持录制浏览器窗口；将 MCP abort signal 转发给 WebMCP 工具执行；使用 ajv 8 按 draft-07 校验第三方开发者工具 schema。发布后主分支继续增强 `for_agents`（页面导航时释放过期快照句柄、按 tab target 追踪标签页、支持未加载的 Chrome 标签页）。最近推送 **2026-12-18 21:00 Asia/Shanghai**。与 Context7 的星差收至 **2,730** |
| **仓库** | https://github.com/ChromeDevTools/chrome-devtools-mcp |

### 7. DeusData/codebase-memory-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 本地代码智能图：把代码/文档/基础设施连成持久图，经 MCP 暴露给 Agent，并支持变更感知测试选择 |
| **Stars** | **50,210**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 突破 5 万星。最新正式版仍为 **v0.13.0**（2026-12-10 04:37 Asia/Shanghai）。本窗口主分支持续活跃（15+ 次提交），包括修复 `uninstall` 汇报执行结果与清理异常恢复（[#3456](https://github.com/DeusData/codebase-memory-mcp/pull/3456)）、修复 JS 构造函数参数解析（[#3447](https://github.com/DeusData/codebase-memory-mcp/pull/3447)）及新增 Rovo CLI 冒烟测试（[#3453](https://github.com/DeusData/codebase-memory-mcp/pull/3453)）。最近推送 **2026-12-21 07:33 Asia/Shanghai** |
| **仓库** | https://github.com/DeusData/codebase-memory-mcp |

### 8. microsoft/playwright-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | Microsoft 官方 Playwright MCP：浏览器导航、点击、填表、截图等——社区高频「默认安装」之一 |
| **Stars** | **41,278**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 发布 **v0.0.88**（2026-12-18 07:28 Asia/Shanghai），聚焦会话隔离与可靠性（无新增工具/选项）：标签页崩溃恢复时保留原命名隔离上下文（[#1907](https://github.com/microsoft/playwright-mcp/pull/1907)，保留 cookies 与 localStorage）；HTTP/SSE 会话按客户端分目录存放自动生成的快照、截图与日志，避免并发客户端互相覆盖产物；同步升级 Playwright 至 `1.67.0-alpha-2026-12-17`。最近推送 **2026-12-18 07:28 Asia/Shanghai** |
| **仓库** | https://github.com/microsoft/playwright-mcp |

### 9. github/github-mcp-server

| 字段 | 内容 |
|------|------|
| **一句话** | GitHub 官方 MCP：Issues / PRs / Actions / 代码搜索等仓库操作一站接入 Agent |
| **Stars** | **35,432**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 发布 **v2.4.1**（2026-12-17 21:32 Asia/Shanghai）：`code_quality` 工具集新增 `list_code_quality_findings`（[#3564](https://github.com/github/github-mcp-server/pull/3564)）、新增 PR 自动合并工具（[#3986](https://github.com/github/github-mcp-server/pull/3986)）、issues 支持 planning statuses（[#3958](https://github.com/github/github-mcp-server/pull/3958)）、纳入 automation 分组、补充 Antigravity CLI MCP 配置文档（[#3961](https://github.com/github/github-mcp-server/pull/3961)）。发布后主分支继续推进：指派 Copilot 处理 issue 前强制要求审批（[#4163](https://github.com/github/github-mcp-server/pull/4163)）、`get_file_contents` 支持 SHA-256 对象 ID（[#4067](https://github.com/github/github-mcp-server/pull/4067)）、可配置 HTTP 日志级别（[#4143](https://github.com/github/github-mcp-server/pull/4143)）、`get_commit` 提示后续分页仍有更多变更文件（[#4131](https://github.com/github/github-mcp-server/pull/4131)）。最近推送 **2026-12-21 08:52 Asia/Shanghai** |
| **仓库** | https://github.com/github/github-mcp-server |

### 10. NVIDIA/SkillSpector

| 字段 | 内容 |
|------|------|
| **一句话** | Agent Skills 安全扫描器：安装前检测恶意模式、提示注入、数据外泄与供应链风险（支持 Claude Code / Codex / MCP skills） |
| **Stars** | **30,140**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | **升至 #10**，突破 3 万星。发布 **v2.14.0**（2026-12-16 02:20 Asia/Shanghai），将 2.13 维护修复与当前扫描器主线合流：支持检测闭合 Markdown 示例与嵌套列表中的命令（并将表头标签视为文档）、追踪经 shell 包装器传递的字面命令与参数（父 shell 可在运行时修改命令时报告不完全检查）、扫描无扩展名 Python 脚本、报告压缩包内未检查内容并纳入 CLI 门禁、安装检查计入活跃高危发现并优先标记已固定包/容器镜像依赖问题。发布后主分支修复 2.13.9 回归（[#1397](https://github.com/NVIDIA/SkillSpector/pull/1397)）并澄清策略撤销时的格式恢复告警（[#1460](https://github.com/NVIDIA/SkillSpector/pull/1460)）。最近推送 **2026-12-19 03:04 Asia/Shanghai**。对规范仓的领先扩至 **1,834** |
| **仓库** | https://github.com/NVIDIA/SkillSpector · 文档 https://docs.nvidia.com/skills/scanning-agent-skills |

### 11. yamadashy/repomix

| 字段 | 内容 |
|------|------|
| **一句话** | 把整个仓库打包成对 LLM 友好的单个文件，并提供 `--mcp` 接入 |
| **Stars** | **30,042**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | **退居 #11**，突破 3 万星。最新正式版仍为 **v1.19.0**（2026-11-08 11:04 Asia/Shanghai）。本窗口主分支非常活跃（15+ 次提交）：新增 Kotlin 与 Lua 的代码压缩支持（[#2178](https://github.com/yamadashy/repomix/pull/2178)）、CI 在每次 PR 和 main 推送时自动验证 Repomix CLI 与 MCP Server（[#2180](https://github.com/yamadashy/repomix/pull/2180)）、基准历史追踪 Bun 与 `--compress`（[#2179](https://github.com/yamadashy/repomix/pull/2179)）。最近推送 **2026-12-20 23:45 Asia/Shanghai** |
| **仓库** | https://github.com/yamadashy/repomix |

### 12. agentskills/agentskills

| 字段 | 内容 |
|------|------|
| **一句话** | **Agent Skills 开放标准**（规范 + 文档）：`SKILL.md` 格式、渐进披露、跨产品互操作的「规范源」 |
| **Stars** | **28,306**（已核实） |
| **许可证** | **Apache-2.0**（代码与规范）；文档 **CC-BY-4.0**（不含规范） |
| **最新更新亮点** | 连续 **5 周**无新提交/推送（最近推送仍为 **2026-11-05 03:47 Asia/Shanghai**），短窗 **+186**。规范文本未改。周边继续出货的是实现而不是规范仓：MCP TS SDK **v2.6.0** 的实验性 Skills 扩展、Context7 **4.9.15**，以及仍停在预发布 v0.1.0、但本窗口刷新了 45 条实现记录的 `ext-skills` |
| **仓库** | https://github.com/agentskills/agentskills · 站点 https://agentskills.io |

#### 附：同赛道小而美 / 桥接 / 本周关注（未进主榜）

| 项目 | Stars（已核实） | 许可证 | 备注 | 链接 |
|------|----------------|--------|------|------|
| obsidianmd/obsidian-skills | 59,445 | MIT | 仍为垂直 skill 包，不入主榜；Δ=+841。发布 **1.2.4**（2026-12-15 01:39 Asia/Shanghai），上架 OpenClaw 的 ClawHub（`openclaw plugins install @obsidian/obsidian`）与 Antigravity Marketplace，Markdown/CLI skill 进一步对齐 vault 的链接、附件、模板与日记配置 | https://github.com/obsidianmd/obsidian-skills |
| VoltAgent/claude-code-skills | 38,356 | MIT | 原名 `awesome-agent-skills`，现请求该名会重定向至此。Δ=+290。本窗仅 1 次 README 提交（移除 star history badge），最近推送 2026-12-15 21:24 Asia/Shanghai | https://github.com/VoltAgent/claude-code-skills |
| oraios/serena | 32,406 | 分组件：SolidLSP **MIT**，应用 **GPL-3.0-or-later**（组合分发走 GPL；GitHub SPDX=NOASSERTION） | 星数仍高于主榜 #10–#12；Δ=+204。本窗默认分支合入 4 次提交（含显式诊断请求拒绝不支持的文件 [#2350](https://github.com/oraios/serena/pull/2350)），最近推送 2026-12-15 05:40 Asia/Shanghai。许可口径不变，暂不入榜 | https://github.com/oraios/serena |
| google/elephant-goldfish-model | 27,770 | Apache-2.0 | Google 官方开源的 Agent 设计/评审插件（带 agent-skills topic）。Δ=+721。本窗默认分支持续推进（8+ 次提交，新增 `egm-resolve` Interactive Walkthrough 模式设计文档 [#678](https://github.com/google/elephant-goldfish-model/pull/678)），最近推送 2026-12-20 21:32 Asia/Shanghai。垂直插件/skill 包，不入主榜 | https://github.com/google/elephant-goldfish-model |
| google-labs-code/stitch-skills | 18,576 | Apache-2.0 | 与 Stitch MCP 配合的 Agent Skills 库。Δ=+582。本窗合入 v1 超时恢复修复（[#155](https://github.com/google-labs-code/stitch-skills/pull/155)）等，最近推送 2026-12-17 06:04 Asia/Shanghai。垂直 skill 包，不入主榜 | https://github.com/google-labs-code/stitch-skills |
| googleapis/mcp-toolbox | 17,315 | Apache-2.0 | Google 官方开源的数据库 MCP Toolbox。Δ=+86。发布 **v1.21.0**（2026-12-18 10:36 Asia/Shanghai），新增 Secret Manager 集成（[#4518](https://github.com/googleapis/mcp-toolbox/pull/4518)）与基于 allowlist 文件的工具过滤（[#4818](https://github.com/googleapis/mcp-toolbox/pull/4818)）；发布后主分支在旧 HTTP API 上拦截含安全参数的工具（[#4689](https://github.com/googleapis/mcp-toolbox/pull/4689)）。最近推送 2026-12-19 23:48 Asia/Shanghai。按口径仍作官方 Server 观察，不改主榜 | https://github.com/googleapis/mcp-toolbox |
| yusufkaraaslan/Skill_Seekers | 15,534 | MIT | 文档站/GitHub/PDF → Claude Skill；Δ=+32。正式版仍为 **v3.11.0**；`development` 分支合入集成 Straitly（[#531](https://github.com/yusufkaraaslan/Skill_Seekers/pull/531)）等。最近推送 2026-12-17 03:51 Asia/Shanghai | https://github.com/yusufkaraaslan/Skill_Seekers |
| Ryze-AI-Adgent/open-seo-mcp-claude-skills | 13,075 | MIT | Δ=**+1,292**，星数再度明显提速（上期仅 +118），但默认分支本窗口仍无新提交（最近推送仍为 2026-12-03 08:16 Asia/Shanghai）。继续观察、不入主榜 | https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills |
| mobile-next/mobile-mcp | 11,482 | Apache-2.0 | 移动端 MCP；Δ=+151。发布 **1.0.23**（2026-12-18 05:30 Asia/Shanghai），升级 `mobilewright` 至 1.3.0（含 mobilecli 1.0.29）、修复以 `-` 开头文本的输入/剪贴板问题（[#591](https://github.com/mobile-next/mobile-mcp/pull/591)）、`MOBILEMCP_AUTH` bearer token 改为恒定时间比对（[#603](https://github.com/mobile-next/mobile-mcp/pull/603)） | https://github.com/mobile-next/mobile-mcp |
| mcp-use/mcp-use | 11,086 | MIT | 全栈 MCP 框架；Δ=+13。发布 **mcp-use@2.14.0**（2026-12-19 05:50 Asia/Shanghai），退出 prerelease 模式并同步发版（[#3317](https://github.com/mcp-use/mcp-use/pull/3317)） | https://github.com/mcp-use/mcp-use |
| awslabs/mcp | 10,047 | Apache-2.0 | AWS 官方开源 MCP Servers 合集；Δ=+23。发布 **`2026.12.20261216105624`**（2026-12-16 20:05 Asia/Shanghai），含 healthomics stdio 本地路径限制（[#5270](https://github.com/awslabs/mcp/pull/5270)）、ZIP 校验与 SVG 转义（[#5268](https://github.com/awslabs/mcp/pull/5268)）、s3-tables 停止记录工具参数值（[#5261](https://github.com/awslabs/mcp/pull/5261)）；发布后修复 aws-transform 提示 Agent 勿在任务上限时重试 StartJob | https://github.com/awslabs/mcp |
| firecrawl/firecrawl-mcp-server | 8,111 | MIT | Firecrawl 官方爬取/搜索 MCP；Δ=+48。主分支 `package.json` 版本升至 **3.46.0**，新增按需 Batch 工具并废弃 Jobs（[#874](https://github.com/firecrawl/firecrawl-mcp-server/pull/874)）。最近推送 2026-12-21 07:25 Asia/Shanghai | https://github.com/firecrawl/firecrawl-mcp-server |
| BrowserMCP/mcp | 7,522 | Apache-2.0 | 控制本机浏览器的 MCP；Δ=+39。打破一个多月沉寂，合入扩展核心修复（恢复因其他扩展操作被 Chrome 拒绝命令的标签页），最近推送 2026-12-16 23:06 Asia/Shanghai | https://github.com/BrowserMCP/mcp |
| QianjieTech/Open-ClaudeSkill | 46 | Apache-2.0 | Skills→任意 MCP Client；Δ=+0。偏静，最近推送仍为 2025-11-13 | https://github.com/QianjieTech/Open-ClaudeSkill |
| aviddiviner/skillsmcp | 27 | MIT | Skills MCP 暴露；Δ=+0。偏静，最近推送仍为 2026-04-09 | https://github.com/aviddiviner/skillsmcp |
| olaservo/skilljack-mcp | 23 | MIT | Skills↔MCP 桥；Δ=+1。发布 **v0.16.0**（2026-12-18 12:29 Asia/Shanghai），支持最多 3 层嵌套分类目录发现 Skills（[#147](https://github.com/olaservo/skilljack-mcp/pull/147)）及本地目录前缀覆盖（如 `myteam=/path` 或 `=/path`，[#148](https://github.com/olaservo/skilljack-mcp/pull/148)） | https://github.com/olaservo/skilljack-mcp |
| sohutv/agent-skills-mcp | 11 | Apache-2.0 | 规范对齐的 Skills MCP；Δ=+0。偏静，最近推送仍为 2026-01-20 | https://github.com/sohutv/agent-skills-mcp |

> **星数异常备忘（已核实但不入榜）**：本周检索仍可见大量高星单仓 Skill / harness / 垂直包，例如 `thedotmack/claude-mem`（**123,617**，Apache-2.0，Δ=+799）、`paperclipai/paperclip`（**123,333**，MIT，open issues 约 6,951，Δ=+1,726）、`tt-a1i/archify`（**112,737**，Apache-2.0，Δ=+3,061）、`KnowifyLab/Understand-Anything`（**97,185**，MIT，Δ=+843；上期记为 `Egonex-AI/Understand-Anything`，现请求会重定向至此）。更宽泛的 `topic:agent-skills` 还出现星数异常偏高的条目（如 `morluto/rea` **505,689** 星，Δ=+7,244）。它们超出本刊「基础设施 / 标准 / MCP Server / Skills↔MCP 桥接」主榜口径；部分增长曲线与 issue 体量仍需警惕刷星。后续仅当其沉淀为清晰的 Skills 标准基建 / MCP 桥 / 官方级 Server 时再评估。

> 检索备忘：`topic:claude-skills` / `topic:agent-skills` / `topic:mcp-server` 会混入垂直 skill 商店、营销 skill 包、工作流平台与 awesome 列表；本刊只保留可二次开发的 Skills/MCP 相关仓，并逐仓 `get_repository` 核实 Stars 与许可证。

---

## Top 3 Demo 说明

> 对应榜单 **#1 / #2 / #5**（#3/#4 为目录/合集，交互 demo 价值较低；改用同属「单仓产品」且热度极高的 Context7）。  
> Top3 与 W51 相同，故**更新既有静态页 footer 为 W52**并微调星数与版本文案：`demos/demo-01-agent-skills.html`、`demo-02-browser-use.html`、`demo-03-context7.html`。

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

**二次开发要点**：实现「目录扫描 → 元数据索引 → 按需读全文」三层即可兼容 Claude Code / Cursor 等；不要在 initialize 时把所有 `SKILL.md` 塞进 system prompt。安装第三方 skill 前可先过 SkillSpector（正式版 **v2.14.0**）。规范仓已连续 5 周无新提交；官方示范仓默认分支本窗口也没有新提交。MCP TS SDK 已到 **v2.6.0**（Skills 改走 `extensions: [skills]`，`attach()` 标记废弃）。Skills 扩展规范仓仍是预发布 **v0.1.0**，但实现清单本窗口新增了 45 条。Office skill 仍以目录内 `LICENSE.txt` 为准。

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

**二次开发要点**：本地用 `uvx --from 'browser-use[cli]' browser-use --mcp`；云端走带 API Key 的 HTTP MCP。MCP 负责「手」，Skills 可另附「怎么测登录流」等规程。正式版仍为 browser-use **1.0.12**；主分支已合入 HTTP 429 瞬态重试恢复（[#6710](https://github.com/browser-use/browser-use/pull/6710)），建议跟踪下一标签。Playwright MCP 已发 **v0.0.88**（崩溃恢复保留隔离上下文、按客户端分目录存放产物）。Chrome DevTools MCP 已发 **v1.17.0**。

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

**二次开发要点**：先 `resolve-library-id` 再 `query-docs`；**库版本为独立入参**（`query-docs` 的 `version` / `ctx7 docs --tag`），不要再指望 `resolve-library-id` 返回版本列表。最新 MCP Bundle 为 **`mcpb-v4.9.15`** / `@upstash/context7-mcp@4.9.15`：实验性 MCP 目录已移除 code navigation 工具，搜索作用域与源码选择器校验有收紧，裸主版本号 `fromVersion` 指向该系列最新版。配置里未展开的 `${CONTEXT7_API_KEY}` 仍会被当作无 Key。

---

## 二次开发速查

| 目标 | 建议起点 | 许可证友好度 |
|------|----------|--------------|
| 实现 / 扩展 Skills 规范 | `agentskills/agentskills`（AAIF / LF Projects 系列项目；已连续 5 周规范仓无新提交）。扩展线对照 `modelcontextprotocol/ext-skills` v0.1.0（仍为预发布；本窗口实现清单新增 45 条） | Apache-2.0 ✅ |
| 抄示范 skill（含文档编辑类） | `anthropics/skills` 各目录（Office skill 为 Apache-2.0；本窗口示范仓默认分支无新提交） | 分目录核对 ⚠️（根目录仍无 SPDX） |
| 写 MCP Server（TS） | 官方 `typescript-sdk` **v2.6.0**（实验性 Events / Tasks / Skills；Skills 改走 `extensions: [skills]`，`attach()` 标记废弃）+ 官方 servers **v2.9.0** | 分目录核对 ⚠️（SDK 仓库级 SPDX 为 NOASSERTION） |
| 安装前扫描第三方 skill | `NVIDIA/SkillSpector`（正式版 **v2.14.0**） | Apache-2.0 ✅ |
| 文档→Skill 生成 | `Skill_Seekers`（正式版仍为 **v3.11.0**；`development` 分支已合入 Straitly 集成） | MIT ✅ |
| Skills → 任意 MCP Client | `skilljack-mcp` **v0.16.0** / `Open-ClaudeSkill` / `skillsmcp`；亦可对照 Context7 4.9.15 与仍为预发布的 ext-skills | MIT / Apache ✅ |
| 编码 Agent 默认三件套 | Context7（**@upstash/context7-mcp@4.9.15**）+ GitHub MCP（**v2.4.1**）+ Playwright MCP（**v0.0.88**） | MIT / MIT / Apache ✅ |
| 浏览器 Agent | browser-use **1.0.12**（主分支已有 429 瞬态重试恢复）或 Playwright MCP v0.0.88；调试可叠加 Chrome DevTools MCP **v1.17.0** | MIT / Apache / BSD ✅ |
| 仓库级上下文打包 | repomix `--mcp`（正式版仍为 v1.19.0；本窗口主分支新增 Kotlin / Lua 压缩） | MIT ✅ |
| 官方参考 Server | 升级到 **v2.9.0** 对应包版本；日期版本 npm 用户需显式安装 filesystem **2.5.0** | 分目录核对 ⚠️ |
| 云厂商 MCP 起步 | `awslabs/mcp` **2026.12.20261216105624**；数据库场景可对照 `googleapis/mcp-toolbox` **v1.21.0** | Apache-2.0 ✅ |
| Skills 选型索引 | `VoltAgent/claude-code-skills`（旧名 `awesome-agent-skills` 会重定向） | MIT ✅ |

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
      "args": ["-y", "@playwright/mcp@0.0.88"]
    },
    "skilljack": {
      "command": "npx",
      "args": ["-y", "@skilljack/mcp", "/path/to/skills"]
    }
  }
}
```

> 使用官方参考 Server 时，请按 v2.9.0 升级：`mcp-server-fetch`、`mcp-server-git` 与 `mcp-server-time` 用 **2026.12.18**，filesystem 用 **2.5.0**，memory 用 **2.2.4**，everything 用 **2.5.0**，sequential-thinking 用 **2.2.2**。若仍停留在日期版本，filesystem 需显式安装 `2.5.0`。filesystem **2.5.0** 把 `read_text_file` 的 `head`/`tail` 改成 64 KiB 分块单次扫描，避免超长行或无换行文件把 CPU 打满。`mcp-server-git` **2026.12.18** 起，`git_remote` 对 `ext::` 一类非 URL remote 输出 `<transport>::<redacted>`，并对 `//user:token@host/...` 按 URL 脱敏。上期已提示的 git 信任模型仍然适用：只把它指向你信任的仓库。

---

## 数据与方法

1. **检索**：cursor-github `search_repositories`（`topic:claude-skills stars:>200`、`topic:agent-skills stars:>500`、`topic:mcp-server stars:>2000`，以及 `org:modelcontextprotocol` 下与 skills 相关的仓库）+ 对 W51 主榜/附录与候选仓逐一 `get_repository` 核实 `stargazers_count`、`license.spdx_id`、`pushed_at`；有近期推送的仓辅以 `list_releases` / `get_release_by_tag` / `list_commits`（窗口起点为上期调研日 2026-12-14 之后）。  
2. **本机 `gh`**：调研走 cursor-github MCP 鉴权账户（gaojiang818）。推送见仓库 commit。  
3. **时间**：API 的 `pushed_at` / `published_at` / commit 时间为 UTC，文中已换算为 **Asia/Shanghai**。  
4. **不做的事**：不伪造 star；不对未开源/混合许可部分做「可自由二次开发」承诺；不对疑似刷星的病毒式 Skill 包机械入榜。不改写或关闭仍未合并的 W45 / W47 / W48 / W49 / W50 / W51 PR。

---

## 下期预告

- 继续跟踪 Agent Skills 在 **AAIF / LF Projects** 治理下的规范修订（规范仓已连续 5 周无新提交）。`modelcontextprotocol/ext-skills` 仍停在预发布 **v0.1.0**，但实现清单本窗口已刷新；MCP TS SDK **v2.6.0** 把 Skills 改到 `extensions: [skills]`  
- `typescript-sdk` **v2.6.0** 的实验性 Events / Tasks / Skills，以及发布后的异步扩展初始化等待修复，是否被 `repomix` 等已迁 v2 的 Server 跟进  
- SkillSpector 与规范仓的星差（现 **1,834**），以及 SkillSpector 对 repomix 的 98★ 领先能否保持  
- 官方参考 Server 在 v2.9.0 之后的公告，尤其是仍停在日期版本、需要显式安装 filesystem **2.5.0** 的用户  
- 观察 Chrome DevTools MCP 是否继续逼近 Context7（星差 **2,730**）；`oraios/serena` 仅在许可表述更清晰、或主应用改为宽松许可后再评估入榜  
- 对病毒式 Skill 仓保持旁观：只记备忘，不进主榜，除非出现标准/协议层贡献

---

*第 9 期完 · 2026-W52*
