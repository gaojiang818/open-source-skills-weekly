# 开源 AI Agent Skills / MCP 周报 · 第 10 期（2026-W53）

> **周期**：2026-12-28 → 2027-01-03（ISO 周次 W53）  
> **时区**：Asia/Shanghai（UTC+8）  
> **调研日**：2026-12-28  
> **范围**：完全开源、可二次开发（优先 MIT / Apache-2.0 / BSD）；覆盖 Agent Skills 标准与生态、Skills↔MCP 桥接、热门 MCP Server  
> **Star 来源**：cursor-github `get_repository` / `search_repositories`（连接账户 gaojiang818）于 **2026-12-28** 拉取；文中标注为「已核实」。  
> **相对上期**：对比 [`reports/2026-W52-open-source-skills.md`](./2026-W52-open-source-skills.md)（调研日 2026-12-21）已核实 Stars。  
> **出刊说明**：W45、W47、W48、W49、W50、W51、W52 的 PR 仍未合入 main；本期从 W52 分支（`40f3a9340e439a82a203998fdd52f43cc1146ad5`）续写为第 10 期。Δ 为约 **7 日**短窗。

---

## 本期速览

| 信号 | 内容 |
|------|------|
| 相对 W52 | 主榜前 12 合计约 **+6,345 stars**（约 7 日短窗，高于上期 +5,898）。**主榜名次无交换**，但多组星差明显变化：`ChromeDevTools/chrome-devtools-mcp`（**64,863**★，**+851**）周增速跃居第二，与 `upstash/context7`（**67,038**★，+296）的星差由上期 2,730 收窄至 **2,175**；`NVIDIA/SkillSpector`（**30,854**★，**+714**）稳坐 #10，对 `yamadashy/repomix`（**30,181**★，+139）的领先由 98★ 扩至 **673★**，对规范仓 `agentskills/agentskills`（**28,468**★，+162）的领先由 1,834 扩至 **2,386**。`anthropics/skills`（**212,835**★，+2,575）继续领涨；`punkpeye/awesome-mcp-servers`（**99,656**★，+243）距 10 万星仅差 **344★** |
| 标准 / 协议层 | 规范仓 `agentskills/agentskills` 已连续 **6 周**无新推送（最近推送仍为 **2026-11-05 03:47 Asia/Shanghai**）。官方示范仓 `anthropics/skills` 打破默认分支沉寂，合入 **#2448**（2026-12-23 03:49 Asia/Shanghai），更新 `claude-api` skill 至 Claude Opus 5.6 / Sonnet 5.6、async tools 与新版 SDK 指南。MCP TypeScript SDK（`modelcontextprotocol/typescript-sdk`，**14,011**★）正式版仍为 **v2.6.0**，默认分支合入 **Server Card 与 AI Catalog 处理器（SEP-2127，[#3426](https://github.com/modelcontextprotocol/typescript-sdk/pull/3426)）**、codemod `.tool()` 注解修复（[#3404](https://github.com/modelcontextprotocol/typescript-sdk/pull/3404)）及 URI 模板变量匹配修复（[#3383](https://github.com/modelcontextprotocol/typescript-sdk/pull/3383)）。Skills 扩展仓 `modelcontextprotocol/ext-skills`（**899**★，Apache-2.0）本窗口无新推送（最近推送仍为 2026-12-19 15:02 Asia/Shanghai，最新标签仍为预发布 **v0.1.0**） |
| 安全 | 官方参考合集 `modelcontextprotocol/servers` 发布 **v2.10.0**（2026-12-26 07:44 Asia/Shanghai），修复 `mcp-server-git`（≤2026.12.18）安全漏洞 **[GHSA-wmqp-mjqx-wrvr](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr)**（在 **2026.12.25** 修复）：此前仅 `git_remote` 脱敏 remote URL，但其他工具或 prompt 报错时直接透传 Git 原始错误信息，部分克隆拉取缺失对象失败时可能将携带 token 的 remote URL 泄露给模型；现所有错误消息统一按 `git_remote` 规则脱敏。同期 `@modelcontextprotocol/server-filesystem` **2.6.0** 新增多项安全与边界防护：整文件文本读取上限 **4 MiB**（[#6006](https://github.com/modelcontextprotocol/servers/pull/6006)）、拒绝 `move_file` 源路径本身为符号链接（[#5997](https://github.com/modelcontextprotocol/servers/pull/5997)）、适配 Node permission model（[#6000](https://github.com/modelcontextprotocol/servers/pull/6000)）；`server-everything` **2.5.1** 将 2025 风格 HTTP 会话绑定到初始化主体（[#5999](https://github.com/modelcontextprotocol/servers/pull/5999)）并升级 TS SDK 至 2.6.0。`github/github-mcp-server` **v2.4.2** 新增安全告警返回字段筛选（[#4201](https://github.com/github/github-mcp-server/pull/4201)）与不含参数/响应内容的工具调用日志及 Copilot 审批前提示（[#4153](https://github.com/github/github-mcp-server/pull/4153) / [#4163](https://github.com/github/github-mcp-server/pull/4163)） |
| 活跃推送（W52 调研日之后） | `modelcontextprotocol/servers`（**v2.10.0**）、`upstash/context7`（**mcpb-v4.9.20** / **@upstash/context7-mcp@4.9.20** / **ctx7@0.13.9**）、`github/github-mcp-server`（**v2.4.2**）、`anthropics/skills`（**#2448**）、`modelcontextprotocol/typescript-sdk`（SEP-2127）、`browser-use/browser-use`（Cloud skill #6829）、`ChromeDevTools/chrome-devtools-mcp`、`DeusData/codebase-memory-mcp`、`microsoft/playwright-mcp`、`yamadashy/repomix`、`punkpeye/awesome-mcp-servers`、`mobile-next/mobile-mcp`（**1.0.24**）、`awslabs/mcp`（**2026.12.20261221092635**）、`mcp-use/mcp-use`（**2.14.1-canary.0**）、`google/elephant-goldfish-model`、`oraios/serena`、`VoltAgent/claude-code-skills`、`firecrawl/firecrawl-mcp-server`、`BrowserMCP/mcp` 等。`NVIDIA/SkillSpector`、`agentskills/agentskills`、`modelcontextprotocol/ext-skills` 本窗口无新推送 |
| 新晋入主榜？ | **无**。检索中仍大量出现高星单仓 Skill / Agent harness / 工作流框架（如 `morluto/rea`、`paperclipai/paperclip`、`garrytan/gstack`、`addyosmani/agent-skills` 等），继续沿用既有主榜收录口径（Skills 规范/生态基础设施 + 通用型开源 MCP Server）。附录中 `obsidianmd/obsidian-skills`（**60,082**★，+637）突破 6 万星、`google/elephant-goldfish-model`（**28,479**★，+709）星数微超规范仓（+11★），均属垂直 skill/插件包，不入主榜；`oraios/serena`（**32,570**★，+164）组合分发仍走 GPL-3.0-or-later，继续留在观察清单 |
| 二次开发注意 | 仓库级无 SPDX 的情况未变（`anthropics/skills`、`modelcontextprotocol/servers`、`modelcontextprotocol/typescript-sdk`）。官方参考 Server 建议直接升级至 **v2.10.0** 对应版本（尤其是 `mcp-server-git` **2026.12.25** 修复错误信息凭据泄露，以及 `server-filesystem` **2.6.0** 4 MiB 读取上限与 symlink 防护）；Python 参考 Server（fetch/git/time）已将 Python 最低版本抬升至 **3.11** 并升级 MCP Python SDK 至 **2.4.0**。Context7 升级至 **@upstash/context7-mcp@4.9.20** / **ctx7@0.13.9** 后，在 Codex 默认沙盒下优先调用项目外全局 `ctx7` |

### 相对 W52 · Stars 差异表（已核实）

| 项目 | W52 | W53 | Δ |
|------|-----|-----|---|
| anthropics/skills | 210,260 | **212,835** | +2,575 |
| browser-use/browser-use | 123,998 | **124,518** | +520 |
| punkpeye/awesome-mcp-servers | 99,413 | **99,656** | +243 |
| modelcontextprotocol/servers | 93,044 | **93,249** | +205 |
| upstash/context7 | 66,742 | **67,038** | +296 |
| ChromeDevTools/chrome-devtools-mcp | 64,012 | **64,863** | +851 |
| DeusData/codebase-memory-mcp | 50,210 | **50,412** | +202 |
| microsoft/playwright-mcp | 41,278 | **41,550** | +272 |
| github/github-mcp-server | 35,432 | **35,598** | +166 |
| NVIDIA/SkillSpector | 30,140 | **30,854** | +714 |
| yamadashy/repomix | 30,042 | **30,181** | +139 |
| agentskills/agentskills | 28,306 | **28,468** | +162 |

> 说明：W52→W53 调研间隔约 7 天；Δ 为短窗变化，不作趋势外推。主榜名次无交换：SkillSpector 对 repomix 的领先由 98★ 扩至 **673★**；Chrome DevTools MCP 与 Context7 的星差由上期 2,730 收窄至 **2,175**；`awesome-mcp-servers` 距 10 万星仅差 344★。

---

## 精选清单（按已核实 Stars 降序，共 12）

### 1. anthropics/skills

| 字段 | 内容 |
|------|------|
| **一句话** | Anthropic 官方示范 Agent Skills 合集（`SKILL.md` + 脚本/资源），是学习 Skills 形态的第一站 |
| **Stars** | **212,835**（已核实） |
| **许可证** | **仓库级无统一 SPDX**（根目录仍无 `LICENSE`）；各 skill 目录多为 **Apache-2.0**（含已改开源的 Office skill）。二次开发请继续分目录核对 LICENSE |
| **最新更新亮点** | 打破默认分支连续多周沉寂：2026-12-23 03:49 Asia/Shanghai 合入 **#2448**（`Update claude-api skill: Claude Opus 5.6, Claude Sonnet 5.6, async tools, and new SDK guides`），同步更新 `claude-api` skill 至 Claude Opus 5.6 / Sonnet 5.6、异步工具与新版 SDK 指南。最近推送 **2026-12-23 03:50 Asia/Shanghai**，短窗 **+2,575** 继续领涨 |
| **仓库** | https://github.com/anthropics/skills |

### 2. browser-use/browser-use

| 字段 | 内容 |
|------|------|
| **一句话** | 开源 Python AI 浏览器 Agent 库，并提供本地 stdio MCP（`browser-use --mcp`）与云端 MCP 端点 |
| **Stars** | **124,518**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **1.0.12**（2026-12-09 05:30 Asia/Shanghai）。本窗口主分支密集迭代（10+ 次提交），重点落地面向 Agent 的 **Cloud skill** 单文件精简版（[#6829](https://github.com/browser-use/browser-use/pull/6829)，保留服务端密钥管理与描述触发词）并修正 `README` / `CLOUD.md` 过时描述（[#6831](https://github.com/browser-use/browser-use/pull/6831)）。最近推送 **2026-12-27 00:58 Asia/Shanghai** |
| **仓库** | https://github.com/browser-use/browser-use |

### 3. punkpeye/awesome-mcp-servers

| 字段 | 内容 |
|------|------|
| **一句话** | 社区最大 MCP Server 精选目录（按类别收录），二次开发前的「选型索引」 |
| **Stars** | **99,656**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 本窗口合入 2 次提交（含为 Praxloop 条目补充 Glama 评分徽章 [#23884](https://github.com/punkpeye/awesome-mcp-servers/pull/23884)）。距 **10 万星**门槛仅差 344★。最近推送 **2026-12-23 09:38 Asia/Shanghai** |
| **仓库** | https://github.com/punkpeye/awesome-mcp-servers |

### 4. modelcontextprotocol/servers

| 字段 | 内容 |
|------|------|
| **一句话** | MCP 官方参考 Server 合集（文件系统、Git、记忆、顺序思考等参考实现） |
| **Stars** | **93,249**（已核实） |
| **许可证** | GitHub 显示 **NOASSERTION**；文档称**新贡献 Apache-2.0**，存量部分仍为 **MIT**——分目录核对 LICENSE。npm 包附带仓库根目录 LICENSE，不改变仓库级 SPDX |
| **最新更新亮点** | 最新发布 **v2.10.0**（2026-12-26 07:44 Asia/Shanghai），发布 5 个更新包：`@modelcontextprotocol/server-everything@2.5.1`、`@modelcontextprotocol/server-filesystem@2.6.0`、`mcp-server-fetch@2026.12.25`、`mcp-server-git@2026.12.25`、`mcp-server-time@2026.12.25`（memory `2.2.4` 与 sequential-thinking `2.2.2` 保持不变）。核心安全修复：**[GHSA-wmqp-mjqx-wrvr](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr)**（`mcp-server-git` **2026.12.25** 对所有工具与 prompt 报错信息执行 remote URL 凭据脱敏，防止部分克隆等错误把带 token 的 URL 泄露给模型）。`server-filesystem` **2.6.0** 新增整文件读取 **4 MiB** 上限（[#6006](https://github.com/modelcontextprotocol/servers/pull/6006)）、`--compact-tree` 紧凑目录树（[#5995](https://github.com/modelcontextprotocol/servers/pull/5995)）、拒绝 symlink 作为 `move_file` 源路径（[#5997](https://github.com/modelcontextprotocol/servers/pull/5997)）、拒绝空 `oldText`（[#5996](https://github.com/modelcontextprotocol/servers/pull/5996)）及兼容 Node permission model（[#6000](https://github.com/modelcontextprotocol/servers/pull/6000)）；TS workspace 统一升级至 TypeScript 7（[#6007](https://github.com/modelcontextprotocol/servers/pull/6007)），`server-everything` **2.5.1** 升级 MCP TS SDK 至 **2.6.0** 并绑定 HTTP 会话主体（[#5999](https://github.com/modelcontextprotocol/servers/pull/5999)）；Python 包升级 MCP Python SDK 至 **2.4.0** 并将 Python 最低版本抬升至 **3.11**（[#6008](https://github.com/modelcontextprotocol/servers/pull/6008)）。最近推送 **2026-12-26 09:33 Asia/Shanghai** |
| **仓库** | https://github.com/modelcontextprotocol/servers |

### 5. upstash/context7

| 字段 | 内容 |
|------|------|
| **一句话** | 为编码 Agent 拉取**版本锚定**的库文档与示例；同时支持 **MCP** 与 **CLI + Skills** 两种接入 |
| **Stars** | **67,038**（已核实） |
| **许可证** | **MIT**（注意：本仓库主要是 MCP/CLI 客户端侧；爬取与后端为私有） |
| **最新更新亮点** | 发布 **`mcpb-v4.9.20`** / `@upstash/context7-mcp@4.9.20` / `ctx7@0.13.9`（2026-12-25 19:01–19:02 Asia/Shanghai）：匿名调用触达托管月度限额时，在 Claude Code CLI（≥2.1.349，[#4363](https://github.com/upstash/context7/pull/4363)）与 GitHub Copilot CLI（[#4365](https://github.com/upstash/context7/pull/4365)）直接弹出原生登录提示；实验性 `grep-code` 工具与 `ctx7 code -C` 上下文行数上限由 10 提升至 **100**，并新增 `-o` / `-v` 与多路径列表支持（[#4364](https://github.com/upstash/context7/pull/4364)）；`find-docs` / `context7-cli` skills 改为优先调用项目外已安装的 `ctx7`（兼容禁用 npm 的项目及 Codex 默认沙盒，`ctx7 setup --cli --codex` 引导全局安装）；修复从 MCP User-Agent 解析含空格客户端名（[#4057](https://github.com/upstash/context7/pull/4057)）。最近推送 **2026-12-26 00:15 Asia/Shanghai** |
| **仓库** | https://github.com/upstash/context7 |

### 6. ChromeDevTools/chrome-devtools-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 官方 Chrome DevTools MCP：让 Agent 控制/检视真实 Chrome（调试、性能、自动化） |
| **Stars** | **64,863**（已核实） |
| **许可证** | **BSD-3-Clause** |
| **最新更新亮点** | 最新正式版仍为 **v1.17.0**（`chrome-devtools-mcp-v1.17.0`，2026-12-17 23:50 Asia/Shanghai）。本窗口主分支持续推进 `for_agents` 能力（10+ 次提交）：统一 `navigate_page` 错误处理并在导航失败后立即停止等待事件、允许 CLI 字符串数组传入带空格的连字符值、补齐 heap snapshot CLI 命令文档、Windows 启动 telemetry watchdog 时启用 `windowsHide`。最近推送 **2026-12-28 00:27 Asia/Shanghai**。短窗 **+851** 位列增速第二，与 Context7 的星差由 2,730 收窄至 **2,175** |
| **仓库** | https://github.com/ChromeDevTools/chrome-devtools-mcp |

### 7. DeusData/codebase-memory-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 本地代码智能图：把代码/文档/基础设施连成持久图，经 MCP 暴露给 Agent，并支持变更感知测试选择 |
| **Stars** | **50,412**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v0.13.0**（2026-12-10 04:37 Asia/Shanghai）。本窗口主分支高频集成（10+ 次提交）：索引管线升级至 **index version 91**，支持无类型 JavaScript 参数从传入字面量推断类型（[#3584](https://github.com/DeusData/codebase-memory-mcp/pull/3584)），并修复路由文件对其 handler 依赖关系（`fix/routes-file-depends-on-its-handlers`）。最近推送 **2026-12-27 22:14 Asia/Shanghai** |
| **仓库** | https://github.com/DeusData/codebase-memory-mcp |

### 8. microsoft/playwright-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | Microsoft 官方 Playwright MCP：浏览器导航、点击、填表、截图等——社区高频「默认安装」之一 |
| **Stars** | **41,550**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版仍为 **v0.0.88**（2026-12-18 07:28 Asia/Shanghai）。本窗口主分支合入 4 次提交：滚动升级 Playwright 至 `1.67.0-alpha-2026-12-21`（[#1922](https://github.com/microsoft/playwright-mcp/pull/1922)）、在 README 明确隔离会话的 storage state 配置键名（[#1923](https://github.com/microsoft/playwright-mcp/pull/1923)），以及 `hono` 等依赖升级。最近推送 **2026-12-26 08:58 Asia/Shanghai** |
| **仓库** | https://github.com/microsoft/playwright-mcp |

### 9. github/github-mcp-server

| 字段 | 内容 |
|------|------|
| **一句话** | GitHub 官方 MCP：Issues / PRs / Actions / 代码搜索等仓库操作一站接入 Agent |
| **Stars** | **35,598**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 发布 **v2.4.2**（2026-12-22 22:34 Asia/Shanghai）：`get_file_blame` 结束 Insiders 限制面向全量开放（[#3914](https://github.com/github/github-mcp-server/pull/3914)）；Dependabot / code scanning / secret scanning 安全告警支持按字段筛选以降低噪音（[#4201](https://github.com/github/github-mcp-server/pull/4201)）；支持可选启用实验性 **MCP File Downloads Extension**（[#4186](https://github.com/github/github-mcp-server/pull/4186)）；`get_commit` 提示后续分页仍有更多变更文件并支持 PR raw patches（[#4131](https://github.com/github/github-mcp-server/pull/4131) / [#4165](https://github.com/github/github-mcp-server/pull/4165)）；支持不含参数/响应内容的工具调用日志及审批优先的 Copilot 工作流提示（[#4153](https://github.com/github/github-mcp-server/pull/4153) / [#4163](https://github.com/github/github-mcp-server/pull/4163)）。发布后主分支新增 `disable_embedded_resources` 特性开关以提升客户端兼容性（[#1956](https://github.com/github/github-mcp-server/pull/1956)）并修复作用域搜索限定符检测（[#4139](https://github.com/github/github-mcp-server/pull/4139)）。最近推送 **2026-12-25 00:24 Asia/Shanghai** |
| **仓库** | https://github.com/github/github-mcp-server |

### 10. NVIDIA/SkillSpector

| 字段 | 内容 |
|------|------|
| **一句话** | Agent Skills 安全扫描器：安装前检测恶意模式、提示注入、数据外泄与供应链风险（支持 Claude Code / Codex / MCP skills） |
| **Stars** | **30,854**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 稳居 **#10**。本窗口无新推送（最近推送仍为 **2026-12-19 03:04 Asia/Shanghai**，最新正式版仍为 **v2.14.0**），但热度延续，短窗 **+714** 位列主榜增速第三：对 `repomix` 的领先由 98★ 扩至 **673★**，对规范仓 `agentskills/agentskills` 的领先由 1,834 扩至 **2,386** |
| **仓库** | https://github.com/NVIDIA/SkillSpector · 文档 https://docs.nvidia.com/skills/scanning-agent-skills |

### 11. yamadashy/repomix

| 字段 | 内容 |
|------|------|
| **一句话** | 把整个仓库打包成对 LLM 友好的单个文件，并提供 `--mcp` 接入 |
| **Stars** | **30,181**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v1.19.0**（2026-11-08 11:04 Asia/Shanghai）。本窗口主分支持续打磨代码压缩能力（10+ 次提交）：新增 `compress-imports` 导入压缩（[#2214](https://github.com/yamadashy/repomix/pull/2214)）、升级 `@repomix/strip-comments` 至 2.7.2（[#2215](https://github.com/yamadashy/repomix/pull/2215)）与 `@repomix/tree-sitter-wasms` 至 0.1.20（[#2216](https://github.com/yamadashy/repomix/pull/2216)）。最近推送 **2026-12-28 09:18 Asia/Shanghai** |
| **仓库** | https://github.com/yamadashy/repomix |

### 12. agentskills/agentskills

| 字段 | 内容 |
|------|------|
| **一句话** | **Agent Skills 开放标准**（规范 + 文档）：`SKILL.md` 格式、渐进披露、跨产品互操作的「规范源」 |
| **Stars** | **28,468**（已核实） |
| **许可证** | **Apache-2.0**（代码与规范）；文档 **CC-BY-4.0**（不含规范） |
| **最新更新亮点** | 连续 **6 周**无新提交/推送（最近推送仍为 **2026-11-05 03:47 Asia/Shanghai**），短窗 **+162**。规范文本未改。周边实现侧本周继续演进：官方示范仓 `anthropics/skills` 更新 `claude-api` skill（#2448）、`browser-use` 落地 Cloud skill（#6829）、Context7 **4.9.20 / ctx7 0.13.9** 优化 skill 在沙盒环境下的全局 CLI 调用；MCP TS SDK 默认分支落地 SEP-2127 Server Card / AI Catalog |
| **仓库** | https://github.com/agentskills/agentskills · 站点 https://agentskills.io |

#### 附：同赛道小而美 / 桥接 / 本周关注（未进主榜）

| 项目 | Stars（已核实） | 许可证 | 备注 | 链接 |
|------|----------------|--------|------|------|
| obsidianmd/obsidian-skills | 60,082 | MIT | **突破 6 万星**；Δ=+637。本窗口无新推送（最近推送仍为 2026-12-15 01:54 Asia/Shanghai，最新正式版 1.2.4）。仍为垂直 skill 包，不入主榜 | https://github.com/obsidianmd/obsidian-skills |
| VoltAgent/claude-code-skills | 38,647 | MIT | 原名 `awesome-agent-skills`。Δ=+291。本窗持续合入社区 skill 目录提交（如 `memorax-work-skill` [#1818](https://github.com/VoltAgent/claude-code-skills/pull/1818)、`aboudjem-ui-ux-suite` [#1830](https://github.com/VoltAgent/claude-code-skills/pull/1830)），最近推送 2026-12-28 04:31 Asia/Shanghai | https://github.com/VoltAgent/claude-code-skills |
| oraios/serena | 32,570 | 分组件：SolidLSP **MIT**，应用 **GPL-3.0-or-later**（组合分发走 GPL；GitHub SPDX=NOASSERTION） | 星数仍高于主榜 #10–#12；Δ=+164。本窗主分支修复配置轮询失败后的仪表盘恢复（[#2398](https://github.com/oraios/serena/pull/2398)）、改用 MCP SDK v2 字段读取客户端元数据（[#2378](https://github.com/oraios/serena/pull/2378)）、升级 Pyrefly 至 1.5.3（[#2376](https://github.com/oraios/serena/pull/2376)），最近推送 2026-12-28 00:48 Asia/Shanghai。许可口径不变，暂不入榜 | https://github.com/oraios/serena |
| google/elephant-goldfish-model | 28,479 | Apache-2.0 | Google 官方开源的 Agent 设计/评审插件（带 agent-skills topic）。Δ=+709，**星数微超规范仓（+11★）**。本窗默认分支持续推进 Format Modules 对称架构接入 `egm-brainstorm` / `egm-draft`（[#697](https://github.com/google/elephant-goldfish-model/pull/697)、[#698](https://github.com/google/elephant-goldfish-model/pull/698)、[#701](https://github.com/google/elephant-goldfish-model/pull/701)），最近推送 2026-12-27 21:32 Asia/Shanghai。垂直插件/skill 包，不入主榜 | https://github.com/google/elephant-goldfish-model |
| google-labs-code/stitch-skills | 19,089 | Apache-2.0 | 与 Stitch MCP 配合的 Agent Skills 库。Δ=+513。本窗合入静态 HTML 图片内联属性边界修复（[#156](https://github.com/google-labs-code/stitch-skills/pull/156)）与保留既有 Stitch 资源（[#146](https://github.com/google-labs-code/stitch-skills/pull/146)），最近推送 2026-12-22 12:53 Asia/Shanghai。垂直 skill 包，不入主榜 | https://github.com/google-labs-code/stitch-skills |
| googleapis/mcp-toolbox | 17,372 | Apache-2.0 | Google 官方开源的数据库 MCP Toolbox。Δ=+57。最新正式版仍为 **v1.21.0**（2026-12-18）；本窗主分支以测试基础设施改进为主（Dataproc 空 RPC 保护 [#4921](https://github.com/googleapis/mcp-toolbox/pull/4921)、Neo4j 迁至 testcontainers [#4708](https://github.com/googleapis/mcp-toolbox/pull/4708) 等），最近推送 2026-12-25 22:59 Asia/Shanghai。按口径仍作官方 Server 观察，不改主榜 | https://github.com/googleapis/mcp-toolbox |
| yusufkaraaslan/Skill_Seekers | 15,566 | MIT | 文档站/GitHub/PDF → Claude Skill；Δ=+32。本窗无新推送（最近推送仍为 2026-12-17 03:51 Asia/Shanghai，正式版仍为 **v3.11.0**） | https://github.com/yusufkaraaslan/Skill_Seekers |
| Ryze-AI-Adgent/open-seo-mcp-claude-skills | 13,179 | MIT | Δ=+104，增速较上期（+1,292）明显回落；默认分支仍无新提交（最近推送仍为 2026-12-03 08:16 Asia/Shanghai）。继续观察、不入主榜 | https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills |
| mobile-next/mobile-mcp | 11,627 | Apache-2.0 | 移动端（iOS/Android）MCP；Δ=+145。发布 **1.0.24**（2026-12-24 23:25 Asia/Shanghai），修复南半球纬度设置（[#627](https://github.com/mobile-next/mobile-mcp/pull/627)）与 Android 原始屏幕转储 UiAutomator XML 处理（[#623](https://github.com/mobile-next/mobile-mcp/pull/623)）；发布后主分支升级 mobilewright 至 1.4.0（[#634](https://github.com/mobile-next/mobile-mcp/pull/634)）。最近推送 2026-12-27 04:14 Asia/Shanghai | https://github.com/mobile-next/mobile-mcp |
| mcp-use/mcp-use | 11,112 | MIT | MCP 客户端/框架；Δ=+26。发布预发布 **mcp-use@2.14.1-canary.0** 与 **@mcp-use/inspector@20.5.1-canary.0**（2026-12-22 03:27 Asia/Shanghai），同步升级 MCP SDK 至 **2.6.0**，修复带解析差异的已注册资源 URI 读取与非法 `resources/read` / `prompts/get` 错误码返回。最近推送 2026-12-23 15:00 Asia/Shanghai | https://github.com/mcp-use/mcp-use |
| awslabs/mcp | 10,074 | Apache-2.0 | AWS 官方 MCP 合集；Δ=+27。发布 **2026.12.20261221092635**（2026-12-21 17:44 Asia/Shanghai），校验 `aws-serverless` `deploy_webapp` 模板值（[#5320](https://github.com/awslabs/mcp/pull/5320)）；发布后主分支修复 `document-loader` 读取旧版 `.doc`/`.ppt` 及 `billing-cost-management` Global 区域限制。最近推送 2026-12-24 09:55 Asia/Shanghai | https://github.com/awslabs/mcp |
| firecrawl/firecrawl-mcp-server | 8,152 | MIT | 网页抓取/结构化提取 MCP；Δ=+41。正式版仍为 **v3.36.1**；本窗主分支修复 URL 模式 `interact` 失败时遗留孤儿会话问题（[#901](https://github.com/firecrawl/firecrawl-mcp-server/pull/901)），最近推送 2026-12-26 18:17 Asia/Shanghai | https://github.com/firecrawl/firecrawl-mcp-server |
| BrowserMCP/mcp | 7,554 | Apache-2.0 | 浏览器扩展形态 MCP；Δ=+32。本窗主分支优化扩展向 hub 上报事件（精简高频噪音事件），最近推送 2026-12-24 10:55 Asia/Shanghai | https://github.com/BrowserMCP/mcp |
| QianjieTech/Open-ClaudeSkill | 46 | Apache-2.0 | 把 Claude Skills 暴露给通用 MCP Client 的桥接；Δ=0，无新推送（最近 2025-11-13） | https://github.com/QianjieTech/Open-ClaudeSkill |
| aviddiviner/skillsmcp | 27 | MIT | 轻量本地 Skills → MCP 桥接；Δ=0，无新推送（最近 2026-04-09） | https://github.com/aviddiviner/skillsmcp |
| olaservo/skilljack-mcp | 23 | MIT | 本地 Skills → MCP 桥接（带资源暴露）；Δ=0。正式版仍为 **v0.16.0**（2026-12-18），最近推送 2026-12-27 07:42 Asia/Shanghai（非默认分支活动） | https://github.com/olaservo/skilljack-mcp |
| sohutv/agent-skills-mcp | 11 | Apache-2.0 | Agent Skills → MCP 桥接参考；Δ=0，无新推送（最近 2026-01-20） | https://github.com/sohutv/agent-skills-mcp |

---

## Top 3 Demo 说明

> 配套 3 个**零依赖本地 HTML 交互 Demo** 已放在仓库 [`demos/`](../demos/)，浏览器直接打开即可体验（无真实 API 调用，不消耗 Token）。点击下方路径可预览源码或下载运行：  
> `demos/demo-01-agent-skills.html` · `demos/demo-02-browser-use.html` · `demos/demo-03-context7.html`。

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

**二次开发要点**：实现「目录扫描 → 元数据索引 → 按需读全文」三层即可兼容 Claude Code / Cursor 等；不要在 initialize 时把所有 `SKILL.md` 塞进 system prompt。安装第三方 skill 前可先过 SkillSpector（正式版 **v2.14.0**）。规范仓已连续 6 周无新提交；官方示范仓 `anthropics/skills` 本窗口恢复更新（#2448 升级 `claude-api` skill 至 Opus 5.6 / Sonnet 5.6 与 async tools）。MCP TS SDK 正式版为 **v2.6.0**（Skills 改走 `extensions: [skills]`），主分支新增 SEP-2127 Server Card / AI Catalog 处理器。Office skill 仍以目录内 `LICENSE.txt` 为准。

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

**二次开发要点**：本地用 `uvx --from 'browser-use[cli]' browser-use --mcp`；云端走带 API Key 的 HTTP MCP。MCP 负责「手」，Skills 可另附「怎么测登录流」等规程（本窗口 browser-use 主分支也提供了精简版 Cloud skill #6829，将密钥保留在服务端）。正式版仍为 browser-use **1.0.12**。Playwright MCP 正式版仍为 **v0.0.88**（主分支已滚动 Playwright 至 `1.67.0-alpha-2026-12-21`）。Chrome DevTools MCP 正式版仍为 **v1.17.0**（主分支持续打磨 `for_agents` 与 `navigate_page` 错误处理）。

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

**二次开发要点**：先 `resolve-library-id` 再 `query-docs`；**库版本为独立入参**（`query-docs` 的 `version` / `ctx7 docs --tag`），不要再指望 `resolve-library-id` 返回版本列表。最新 MCP Bundle 升至 **`mcpb-v4.9.20`** / `@upstash/context7-mcp@4.9.20`（配套 `ctx7@0.13.9`）：Claude Code CLI 与 GitHub Copilot CLI 触达月度匿名限额时支持原生登录提示；实验性 `grep-code` 与 `ctx7 code -C` 上下文行数上限扩至 100 并支持 `-o`/`-v`/多路径；在 Codex 默认沙盒或禁用 npm 的项目中，`find-docs` / `context7-cli` skills 优先使用全局安装的 `ctx7`。

---

## 二次开发速查

| 目标 | 建议起点 | 许可证友好度 |
|------|----------|--------------|
| 实现 / 扩展 Skills 规范 | `agentskills/agentskills`（AAIF / LF Projects 系列项目；已连续 6 周规范仓无新提交）。扩展线对照 `modelcontextprotocol/ext-skills` v0.1.0（仍为预发布） | Apache-2.0 ✅ |
| 抄示范 skill（含文档编辑类） | `anthropics/skills` 各目录（Office skill 为 Apache-2.0；本窗口 `claude-api` skill 已更新至 Opus/Sonnet 5.6） | 分目录核对 ⚠️（根目录仍无 SPDX） |
| 写 MCP Server（TS） | 官方 `typescript-sdk` **v2.6.0**（Skills 改走 `extensions: [skills]`；主分支新增 SEP-2127 Server Card / AI Catalog）+ 官方 servers **v2.10.0** | 分目录核对 ⚠️（SDK 仓库级 SPDX 为 NOASSERTION） |
| 安装前扫描第三方 skill | `NVIDIA/SkillSpector`（正式版 **v2.14.0**） | Apache-2.0 ✅ |
| 文档→Skill 生成 | `Skill_Seekers`（正式版仍为 **v3.11.0**） | MIT ✅ |
| Skills → 任意 MCP Client | `skilljack-mcp` **v0.16.0** / `Open-ClaudeSkill` / `skillsmcp`；亦可对照 Context7 4.9.20 与仍为预发布的 ext-skills | MIT / Apache ✅ |
| 编码 Agent 默认三件套 | Context7（**@upstash/context7-mcp@4.9.20**）+ GitHub MCP（**v2.4.2**）+ Playwright MCP（**v0.0.88**） | MIT / MIT / Apache ✅ |
| 浏览器 Agent | browser-use **1.0.12**（主分支已增 Cloud skill #6829）或 Playwright MCP v0.0.88；调试可叠加 Chrome DevTools MCP **v1.17.0** | MIT / Apache / BSD ✅ |
| 仓库级上下文打包 | repomix `--mcp`（正式版仍为 v1.19.0；本窗口主分支新增 `compress-imports` 导入压缩） | MIT ✅ |
| 官方参考 Server | 升级到 **v2.10.0** 对应包版本（`mcp-server-git` **2026.12.25** 修 GHSA-wmqp-mjqx-wrvr；filesystem **2.6.0** 加 4 MiB 上限与 symlink 防护） | 分目录核对 ⚠️ |
| 云厂商 MCP 起步 | `awslabs/mcp` **2026.12.20261221092635**；数据库场景可对照 `googleapis/mcp-toolbox` **v1.21.0** | Apache-2.0 ✅ |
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

> 使用官方参考 Server 时，请按 **v2.10.0** 升级：`mcp-server-fetch`、`mcp-server-git` 与 `mcp-server-time` 用 **2026.12.25**（要求 **Python ≥ 3.11**），filesystem 用 **2.6.0**，everything 用 **2.5.1**，memory 保持 **2.2.4**，sequential-thinking 保持 **2.2.2**。`mcp-server-git` **2026.12.25** 修复了 [GHSA-wmqp-mjqx-wrvr](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr)：不再仅在 `git_remote` 中脱敏，而是对所有工具与 prompt 错误消息中的 remote URL 统一脱敏，避免部分克隆失败时将带 token 的 URL 暴露给模型。`server-filesystem` **2.6.0** 将整文件文本读取上限收紧至 4 MiB 并拒绝移动 symlink 源路径。

---

## 数据与方法

1. **检索**：cursor-github `search_repositories`（`topic:claude-skills stars:>200`、`topic:agent-skills stars:>500`、`topic:mcp-server stars:>2000`，以及 `org:modelcontextprotocol` 下相关仓库）+ 对 W52 主榜/附录与候选仓逐一 `get_repository` 核实 `stargazers_count`、`license.spdx_id`、`pushed_at`；有近期推送的仓辅以 `list_releases` / `list_commits`（窗口起点为上期调研日 2026-12-21 之后）。  
2. **本机 `gh`**：调研走 cursor-github MCP 鉴权账户（gaojiang818）。推送见仓库 commit。  
3. **时间**：API 的 `pushed_at` / `published_at` / commit 时间为 UTC，文中已换算为 **Asia/Shanghai**。  
4. **不做的事**：不伪造 star；不对未开源/混合许可部分做「可自由二次开发」承诺；不对疑似刷星的病毒式 Skill 包机械入榜。不改写或关闭仍未合并的 W45 / W47 / W48 / W49 / W50 / W51 / W52 PR。

---

## 下期预告

- 跟踪 `punkpeye/awesome-mcp-servers`（现 **99,656**★）是否在下周（2027-W01）正式突破 **10 万星**  
- 观察 Chrome DevTools MCP（**64,863**★，周增 +851）能否继续逼近 Context7（**67,038**★，星差已收至 **2,175**）  
- 继续跟踪 Agent Skills 规范仓（已连续 6 周无新提交）与 `modelcontextprotocol/ext-skills`（预发布 v0.1.0）的新年动态；观察 `typescript-sdk` 的 SEP-2127 Server Card / AI Catalog 是否进入下个正式版  
- 跟踪 `mcp-use/mcp-use` 2.14.1 正式版及 `browser-use` 下一个正式标签（1.0.12 之后）  
- `oraios/serena` 仅在许可表述更清晰、或主应用改为宽松许可后再评估入榜；对病毒式 Skill 仓保持旁观，仅记备忘

---

*第 10 期完 · 2026-W53*
