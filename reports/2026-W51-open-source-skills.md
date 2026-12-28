# 开源 AI Agent Skills / MCP 周报 · 第 8 期（2026-W51）

> **周期**：2026-12-14 → 2026-12-20（ISO 周次 W51）  
> **时区**：Asia/Shanghai（UTC+8）  
> **调研日**：2026-12-14  
> **范围**：完全开源、可二次开发（优先 MIT / Apache-2.0 / BSD）；覆盖 Agent Skills 标准与生态、Skills↔MCP 桥接、热门 MCP Server  
> **Star 来源**：cursor-github `get_repository` / `search_repositories`（连接账户 gaojiang818）于 **2026-12-14** 拉取；文中标注为「已核实」。  
> **相对上期**：对比 [`reports/2026-W50-open-source-skills.md`](./2026-W50-open-source-skills.md)（调研日 2026-12-07）已核实 Stars。  
> **出刊说明**：W45、W47、W48、W49、W50 的 PR 仍未合入 main；本期从 W50 分支续写为第 8 期。Δ 为约 **7 日**短窗。

---

## 本期速览

| 信号 | 内容 |
|------|------|
| 相对 W50 | 主榜前 12 名次**未变**。合计约 **+8,129 stars**（约 7 日短窗）。`anthropics/skills`（**+2,616**）仍领涨，尽管本窗口默认分支无新提交；`ChromeDevTools/chrome-devtools-mcp`（**+2,220**）次之。Chrome DevTools MCP 与 Context7 的星差由上期约 4,636 再收至约 **2,794**；SkillSpector 对规范仓的领先由约 1,057 扩至约 **1,522** |
| 标准 / 协议层 | 规范仓 `agentskills/agentskills` 已连续**四周**无新推送（最近推送仍约 **2026-11-05 03:47 Asia/Shanghai**）。官方示范仓 `anthropics/skills` 本窗口默认分支同样无新提交。MCP TypeScript SDK 发布 **v2.5.0**（约 **2026-12-08 23:44 Asia/Shanghai**）：实验性 server/client extensions、可选 OpenTelemetry，以及 `structuredContent` 没有 `content` 时自动补一段 JSON 文本。官方参考 Server 在 **v2.8.0** 里把该 SDK 升到 **2.5.0**。Skills 扩展仓 `modelcontextprotocol/ext-skills`（**887**★，Apache-2.0）最新标签仍为预发布 **v0.1.0**（2026-11-20）；默认分支最近提交约 **2026-11-30 00:09 Asia/Shanghai**（仓库 `pushed_at` 约 **2026-12-10 09:00**，默认分支本窗口无新提交） |
| 安全 | 官方参考合集 `modelcontextprotocol/servers` 发布 **v2.8.0**（约 **2026-12-11 16:00 Asia/Shanghai**）。`mcp-server-fetch` **2026.12.11** 修复压缩体在解码后几乎为空时仍被无界读取的问题（[GHSA-hv7x-73r7-c6pf](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-hv7x-73r7-c6pf)），并补完 v2.7.0 未做完的页面简化时限、全平台内存限制与并发上限（[GHSA-3xw7-4r9f-3qf8](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3xw7-4r9f-3qf8)）。filesystem **2.4.3** 补完「只读目录被改名进已校验路径」后的写入（[GHSA-xchx-7969-4mm4](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-xchx-7969-4mm4)）。**请先读再升 `mcp-server-git`**： **2026.12.11** **撤掉针对恶意仓库的加固**，改为跟随 Git 自己的信任模型，只应指向你信任的仓库。time 仍为 **2026.12.5**；memory **2.2.3**、everything **2.4.1**、sequential-thinking **2.2.1** 本版没有新包。日期版本的 npm 包仍需**显式**安装 filesystem **2.4.3**。v2.8.0 **未声称**修复 Windows 上 filesystem「先改再改回」的交换漏检 |
| 活跃推送（W50 调研日之后） | `modelcontextprotocol/servers`（**v2.8.0**）、`microsoft/playwright-mcp`（**v0.0.87**）、`ChromeDevTools/chrome-devtools-mcp`（**v1.16.0**，其后主分支继续迭代）、`browser-use/browser-use`（**1.0.12**）、`upstash/context7`（**@upstash/context7-mcp@4.9.9**，CLI **ctx7@0.13.3**）、`DeusData/codebase-memory-mcp`（**v0.13.0**）、`github/github-mcp-server`（automation / planning 工具，尚未发新版）、`NVIDIA/SkillSpector`（Pi 报告路径修复，尚未打新标签）、`yamadashy/repomix`（依赖更新）、`punkpeye/awesome-mcp-servers`、`mobile-next/mobile-mcp`（**1.0.22**）、`mcp-use/mcp-use`（**2.13.3**）、`awslabs/mcp`、`googleapis/mcp-toolbox`（**v1.20.0**）、`firecrawl/firecrawl-mcp-server` 等。`agentskills/agentskills`、`anthropics/skills`、`obsidianmd/obsidian-skills` 默认分支本窗口无新提交 |
| 新晋入主榜？ | **无**。检索仍大量涌入高星单仓 Skill / Agent harness / 垂直 skill 包。`oraios/serena`（**32,202**）仍高于主榜 #10–#12；本周重读根目录许可说明，组合分发仍走 GPL-3.0-or-later，暂不入榜。`obsidianmd/obsidian-skills`（**58,604**，短窗 **+1,805**）仍为垂直 skill 包。附录目录仓现用名为 [`VoltAgent/claude-code-skills`](https://github.com/VoltAgent/claude-code-skills)（请求 `awesome-agent-skills` 会重定向至此） |
| 二次开发注意 | 仓库级无 SPDX 的情况未变（`anthropics/skills`、`modelcontextprotocol/servers`、`modelcontextprotocol/typescript-sdk`）。升级官方 git Server 前先接受「仓库受信任」这一模型变化。Playwright MCP **v0.0.87** 起，MCP 浏览器默认不再自动暴露给 dashboard 或其他 Playwright 客户端。SDK v2.5.0 起，只返回 `structuredContent`、不带 `content` 的工具结果会多一段 JSON 文本；要保持旧行为需显式返回 `content: []` |

### 相对 W50 · Stars 差异表（已核实）

| 项目 | W50 | W51 | Δ |
|------|-----|-----|---|
| anthropics/skills | 205,160 | **207,776** | +2,616 |
| browser-use/browser-use | 122,907 | **123,395** | +488 |
| punkpeye/awesome-mcp-servers | 98,887 | **99,146** | +259 |
| modelcontextprotocol/servers | 92,605 | **92,841** | +236 |
| upstash/context7 | 65,989 | **66,367** | +378 |
| ChromeDevTools/chrome-devtools-mcp | 61,353 | **63,573** | +2,220 |
| DeusData/codebase-memory-mcp | 49,708 | **49,985** | +277 |
| microsoft/playwright-mcp | 40,614 | **40,994** | +380 |
| github/github-mcp-server | 35,027 | **35,253** | +226 |
| yamadashy/repomix | 29,673 | **29,887** | +214 |
| NVIDIA/SkillSpector | 28,992 | **29,642** | +650 |
| agentskills/agentskills | 27,935 | **28,120** | +185 |

> 说明：W50→W51 调研间隔约 7 天；Δ 为短窗变化，不作趋势外推。主榜名次与上期相同。Chrome DevTools MCP 与 Context7 的星差由上期约 4,636 收至约 **2,794**。

---

## 精选清单（按已核实 Stars 降序，共 12）

### 1. anthropics/skills

| 字段 | 内容 |
|------|------|
| **一句话** | Anthropic 官方示范 Agent Skills 合集（`SKILL.md` + 脚本/资源），是学习 Skills 形态的第一站 |
| **Stars** | **207,776**（已核实） |
| **许可证** | **仓库级无统一 SPDX**（根目录仍无 `LICENSE`）；各 skill 目录多为 **Apache-2.0**（含已改开源的 Office skill）。二次开发请继续分目录核对 LICENSE |
| **最新更新亮点** | 本窗口默认分支**无新提交**。仓库最近推送仍约 **2026-12-05 01:29 Asia/Shanghai**（上期已报的 claude-api skill 更新）。短窗星数仍 **+2,616**，继续领涨 |
| **仓库** | https://github.com/anthropics/skills |

### 2. browser-use/browser-use

| 字段 | 内容 |
|------|------|
| **一句话** | 开源 Python AI 浏览器 Agent 库，并提供本地 stdio MCP（`browser-use --mcp`）与云端 MCP 端点 |
| **Stars** | **123,395**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版 **1.0.12**（约 **2026-12-09 05:30 Asia/Shanghai**）：动作高亮改用 DevTools overlay 绘制，不再往页面注入元素，页面脚本看不到它（[#6611](https://github.com/browser-use/browser-use/pull/6611)）；`browser-harness` **0.1.16**（CLI 用量事件只带大小、云浏览器后台标签截图、可选 CDP deny list）；OpenRouter 模型的 Bedrock strict-tool 修复（[#6600](https://github.com/browser-use/browser-use/pull/6600)）；README、PyPI 摘要与 MCP registry 改为「Stealth browser infrastructure for AI agents」。发布后主分支为发往 Google Gemini 的请求补上 browser-use user-agent（[#6659](https://github.com/browser-use/browser-use/pull/6659)），尚未打新标签。仓库最近推送约 **2026-12-12 11:48 Asia/Shanghai** |
| **仓库** | https://github.com/browser-use/browser-use |

### 3. punkpeye/awesome-mcp-servers

| 字段 | 内容 |
|------|------|
| **一句话** | 社区最大 MCP Server 精选目录（按类别收录），二次开发前的「选型索引」 |
| **Stars** | **99,146**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最近推送约 **2026-12-13 20:11 Asia/Shanghai**；本窗口继续收录社区 Server（如 Workplace 下的 workspace、Marketing 下的 Hypertxt、doc2schema、mcp-broker 等） |
| **仓库** | https://github.com/punkpeye/awesome-mcp-servers |

### 4. modelcontextprotocol/servers

| 字段 | 内容 |
|------|------|
| **一句话** | MCP 官方参考 Server 合集（文件系统、Git、记忆、顺序思考等参考实现） |
| **Stars** | **92,841**（已核实） |
| **许可证** | GitHub 显示 **NOASSERTION**；文档称**新贡献 Apache-2.0**，存量部分仍为 **MIT**——分目录核对 LICENSE。npm 包附带仓库根目录 LICENSE，不改变仓库级 SPDX |
| **最新更新亮点** | 最新发布 **v2.8.0**（约 **2026-12-11 16:00 Asia/Shanghai**），完整说明见 [v2.8.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0)。`mcp-server-fetch` **2026.12.11**：压缩响应若解码后几乎为空，编码字节现在也有上限（超出响应上限后再读最多 64 KiB，[GHSA-hv7x-73r7-c6pf](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-hv7x-73r7-c6pf)）；页面简化改为每页一个 60 秒期限、macOS/Windows 与 Linux 都限制子进程内存，并且所有客户端合计最多同时简化 4 页（`--max-concurrent-extractions` / `FETCH_MAX_CONCURRENT_EXTRACTIONS`，1–64），补完 [GHSA-3xw7-4r9f-3qf8](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3xw7-4r9f-3qf8)。另外不再从工作目录解析 `node`、`npm` 或 `taskkill`。filesystem **2.4.3**：写入前按身份比对目标目录及其上级，拒绝写进被改名进来的 `--read-only-dir`（[GHSA-xchx-7969-4mm4](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-xchx-7969-4mm4)）；`edit_file` 保留混合换行文件里未改动行的换行、并发编辑不再丢一次修改，并写明**跨进程不协调**；`search_files` 会跳过列出父目录之后被换成外部链接的子目录。**`mcp-server-git` 2026.12.11 的版本号表达不出这次变化**：按 [#5839](https://github.com/modelcontextprotocol/servers/issues/5839)，Server **移除对恶意仓库的加固**，改为 Git 自己的安全模型。所操作的仓库被视为受信任，边界是 Git 的 `safe.directory`。仓库自身配置、hook、属性或内容让 Git 去跑程序、或触及仓库之外，Server 不再拦截。工具参数逃出 `--repository`、往 Git 命令注入选项、或暴露凭据，仍会拒绝。换来的是：不再要求最低 Git 版本，Git LFS 与 partial clone 可用，仓库配置的 filter / driver / hook 会照常运行。`git_merge` 与 `git_checkout` 不再比对应的 git 命令更严，并标为 `destructiveHint: true`（合并可能覆盖被忽略但被源分支跟踪的文件；替换已检出 submodule 会删掉其中文件）。`git_commit` 在存在 `MERGE_AUTOSTASH` 时拒绝结束合并。升级前请读 [Security model](https://github.com/modelcontextprotocol/servers/blob/main/src/git/README.md#security-model)。time 仍为 **2026.12.5**；memory / everything / sequential-thinking 包版本未变。同一次发布把 MCP TypeScript SDK 升到 **2.5.0**。仓库 `pushed_at` 约 **2026-12-13 17:08 Asia/Shanghai**；默认分支最新提交是 v2.8.0 合并（约 **2026-12-11 15:52 Asia/Shanghai**） |
| **仓库** | https://github.com/modelcontextprotocol/servers |

### 5. upstash/context7

| 字段 | 内容 |
|------|------|
| **一句话** | 为编码 Agent 拉取**版本锚定**的库文档与示例；同时支持 **MCP** 与 **CLI + Skills** 两种接入 |
| **Stars** | **66,367**（已核实） |
| **许可证** | **MIT**（注意：本仓库主要是 MCP/CLI 客户端侧；爬取与后端为私有） |
| **最新更新亮点** | MCP 包已发至 **@upstash/context7-mcp@4.9.9**（约 **2026-12-10 22:54 Asia/Shanghai**）。**4.9.7**（约 **2026-12-07 17:59**）把「何时该调用」的首行说明做成所有 Server（含 stdio / 自托管）的默认；托管端可在启动时从实验配置读取 A/B 文案，不必为改提示再发一版。**4.9.8**（约 **2026-12-08 20:45**）给已经设置 `anthropic/alwaysLoad` 的工具加上 `antigravity/alwaysLoad`。**4.9.9** 把工具调用 `_meta` 里的客户端会话 ID 交给 Context7 API，便于按一次 Agent 对话归并用量。CLI 新发 **ctx7@0.13.2**（约 **2026-12-08 20:44**：`setup` / `remove --project` 不再跟随指向项目外的符号链接）与 **ctx7@0.13.3**（约 **2026-12-09 20:54**：走 `HTTPS_PROXY` / `HTTP_PROXY`，并遵守 `NO_PROXY`；回环地址始终直连）。同窗口文档还覆盖 on-prem 用量保留与导出、只读成员、OIDC 公共客户端、AD FS 组声明，以及 MCP gateway 资源别名等。仓库最近推送约 **2026-12-13 05:45 Asia/Shanghai** |
| **仓库** | https://github.com/upstash/context7 |

### 6. ChromeDevTools/chrome-devtools-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 官方 Chrome DevTools MCP：让 Agent 控制/检视真实 Chrome（调试、性能、自动化） |
| **Stars** | **63,573**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版 **v1.16.0**（约 **2026-12-09 22:53 Asia/Shanghai**）：把上期还在主分支的能力发出版本——元素范围的无障碍快照（[#3506](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3506)）、`--rpc-timeout`（工具 `--timeout` 不再延长 CLI 等待，[#3639](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3639)），并默认打开 DevTools comments 工具。同时修正扩展超时上报、用专门的导航事件检测新文档、结算被取消的 `evaluate_script`、接受空白 prompt 响应，以及 Chrome 退出后保持日志文件打开。发布后主分支（约至 **2026-12-12 01:44 Asia/Shanghai**）继续加入 `performance_analyze_custom_track`、`screencast_start` 可录浏览器窗口并移除已弃用的 `--experimentalScreencast`、把 Lighthouse 滚到 **13.8.0**、把 MCP abort 信号转给 WebMCP 工具执行，以及在并未去取 CrUX 时不再声称数据缺失。短窗星数 **+2,220**，与 Context7 的差距收至约 **2,794** |
| **仓库** | https://github.com/ChromeDevTools/chrome-devtools-mcp |

### 7. DeusData/codebase-memory-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | 本地代码智能图：把代码/文档/基础设施连成持久图，经 MCP 暴露给 Agent，并支持变更感知测试选择 |
| **Stars** | **49,985**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版 **v0.13.0**（约 **2026-12-10 04:37 Asia/Shanghai**）。发布说明称这是自 v0.12.1 以来的稳定性与准确度版本，并给出项目自己的 `CALLS` 边对照（相对 2026-11-13 的 main，120 个开源仓库、13 种语言）：精确率 84.4% → 87.7%，召回率 66.5% → 68.4%。要点包括不再在没有接收者关联时按名字绑定成员调用，以及减少两次运行之间图不一致。发布后主分支仍在合入语言修复（Java 嵌套 import / record pattern、TypeScript 解构成员、Rust 已核实 import、安装时刷新过期 skill 等）。仓库最近推送约 **2026-12-14 09:13 Asia/Shanghai** |
| **仓库** | https://github.com/DeusData/codebase-memory-mcp |

### 8. microsoft/playwright-mcp

| 字段 | 内容 |
|------|------|
| **一句话** | Microsoft 官方 Playwright MCP：浏览器导航、点击、填表、截图等——社区高频「默认安装」之一 |
| **Stars** | **40,994**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版 **v0.0.87**（约 **2026-12-11 06:52 Asia/Shanghai**）。整页文本快照带修订名（如 `Snapshot r1`），动作回复会附上相对上一修订的小变化，或写明 `None`；显式 `browser_snapshot` 仍只返回所要快照。`browser_route`（`--caps=network`）可按 `resourceType` 过滤、中止、用 `bodyFile` 回应、加 CORS `allowOrigin`，或 `upstream` 到另一个 HTTP(S) URL。`--extension` 可加 `--resume-session` 自动接回同名灰色标签组，以及 `--close-tabs-on-disconnect` 在断开时关掉该会话的标签，两者默认都关。MCP 浏览器**不再自动**暴露给 Playwright dashboard 或其他客户端，需要时用 `--bind`。`browser_console_messages` / `browser_network_requests` 纳入 service worker；Chromium 的 `browser_start_video` 默认改为 AV1 MP4；`--cdp-endpoint` 接受 `remote-debugging://chrome` 与 `extension://chrome/<profile>`；`browser_take_screenshot` 可用 `omitBackground`；`browser_evaluate` 可选 `format: "string"` 或 `"json"`。其后默认分支仅有 GitHub Actions 的 setup-node 升级。仓库最近推送约 **2026-12-12 07:07 Asia/Shanghai** |
| **仓库** | https://github.com/microsoft/playwright-mcp |

### 9. github/github-mcp-server

| 字段 | 内容 |
|------|------|
| **一句话** | GitHub 官方 MCP：Issues / PRs / Actions / 代码搜索等仓库操作一站接入 Agent |
| **Stars** | **35,253**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v2.3.0**（上期已报）。本窗口主分支合入 automation 分组与 Copilot 任务状态工具（[#3859](https://github.com/github/github-mcp-server/pull/3859)），以及 issue 的 planning 状态（[#3958](https://github.com/github/github-mcp-server/pull/3958)），其余有一笔 UI 依赖更新，尚未打新版本标签。上期已合入主分支的 pull request auto-merge 工具因此也仍未发版。仓库最近推送约 **2026-12-14 08:11 Asia/Shanghai** |
| **仓库** | https://github.com/github/github-mcp-server |

### 10. yamadashy/repomix

| 字段 | 内容 |
|------|------|
| **一句话** | 把整个仓库打包成对 LLM 友好的单个文件，并提供 `--mcp` 接入 |
| **Stars** | **29,887**（已核实） |
| **许可证** | **MIT** |
| **最新更新亮点** | 最新正式版仍为 **v1.19.0**（MCP 已迁 TS SDK v2，此前已报）。本窗口默认分支可见提交都是依赖与网站的非主要版本更新，没有新的功能标签，也还没有跟进本周的 SDK **2.5.0**。仓库最近推送约 **2026-12-13 14:06 Asia/Shanghai** |
| **仓库** | https://github.com/yamadashy/repomix |

### 11. NVIDIA/SkillSpector

| 字段 | 内容 |
|------|------|
| **一句话** | Agent Skills 安全扫描器：安装前检测恶意模式、提示注入、数据外泄与供应链风险（支持 Claude Code / Codex / MCP skills） |
| **Stars** | **29,642**（已核实） |
| **许可证** | **Apache-2.0** |
| **最新更新亮点** | 最新正式版仍为 **v2.13.9**（上期已报，约 **2026-12-04 18:23 Asia/Shanghai**）。本窗口主分支尚未打新标签，可见修复包括：把 Pi 报告发布锚定到已校验目录、用无符号值比较目录身份，并在报告父路径不是目录或 CLI 过期时给出明确名称；以及无扩展名 Python 与 Markdown 示例的静态覆盖（[#1334](https://github.com/NVIDIA/SkillSpector/pull/1334)）。仓库最近推送约 **2026-12-12 01:47 Asia/Shanghai**。短窗星数 **+650**，对规范仓的领先扩至约 **1,522** |
| **仓库** | https://github.com/NVIDIA/SkillSpector · 文档 https://docs.nvidia.com/skills/scanning-agent-skills |

### 12. agentskills/agentskills

| 字段 | 内容 |
|------|------|
| **一句话** | **Agent Skills 开放标准**（规范 + 文档）：`SKILL.md` 格式、渐进披露、跨产品互操作的「规范源」 |
| **Stars** | **28,120**（已核实） |
| **许可证** | **Apache-2.0**（代码与规范）；文档 **CC-BY-4.0**（不含规范） |
| **最新更新亮点** | 本窗口仍**无新提交**，已连续四周。最近推送仍约 **2026-11-05 03:47 Asia/Shanghai**。规范文本未改。周边继续出货的是实现而不是规范仓：Context7 4.9.7–4.9.9、官方 TS SDK v2.5.0，以及仍停在预发布 v0.1.0 的 `ext-skills`。短窗 **+185**，与 SkillSpector 的星差继续拉大 |
| **仓库** | https://github.com/agentskills/agentskills · 站点 https://agentskills.io |

#### 附：同赛道小而美 / 桥接 / 本周关注（未进主榜）

| 项目 | Stars（已核实） | 许可证 | 备注 | 链接 |
|------|----------------|--------|------|------|
| obsidianmd/obsidian-skills | 58,604 | MIT | 仍为垂直 skill 包，不入主榜；短窗 **+1,805**。本窗口默认分支无新提交，最新正式版仍为 **1.2.3**（上期已报） | https://github.com/obsidianmd/obsidian-skills |
| VoltAgent/claude-code-skills | 38,066 | MIT | 原名 `awesome-agent-skills`，现请求该名会重定向至此。Δ=+200。本窗口默认分支继续把社区 skill 包写进 README（fintech-skills、stringers、tasteray/skills 等）。最近推送约 **2026-12-13 11:13 Asia/Shanghai** | https://github.com/VoltAgent/claude-code-skills |
| oraios/serena | 32,202 | 分组件：SolidLSP **MIT**，应用 **GPL-3.0-or-later**（组合分发走 GPL；GitHub SPDX=NOASSERTION）。本周重读根目录许可说明，口径未变 | 星数仍超主榜 #10–#12；Δ=+188。本窗口主分支加入 `start-mcp-server --headless`、ext 门面自动注册项目、按 shebang 路由无扩展名脚本，以及经语言服务的类型层级（`find_type_hierarchy`，[#2023](https://github.com/oraios/serena/pull/2023)）。最新正式版仍为 **v2.1.0**（2026-10-19）。许可口径不变，暂不入榜 | https://github.com/oraios/serena |
| googleapis/mcp-toolbox | 17,229 | Apache-2.0 | Google 官方开源的数据库 MCP Toolbox。Δ=+102。最新正式版 **v1.20.0**（约 **2026-12-11 13:05 Asia/Shanghai**）：BigQuery 列表可加 limit/prefix、预置 looker-agents 配置、可用环境变量限制 sources 与 tools。发布后主分支还有 skills 子命令的 flag 注入 / 路径穿越 / 环境变量覆盖 / 密钥泄露修复（[#4702](https://github.com/googleapis/mcp-toolbox/pull/4702)），以及 MCP App 的 CSP、Origin 与 `/ui` 响应头加固（[#4703](https://github.com/googleapis/mcp-toolbox/pull/4703)），尚未另见更新的版本标签。按口径仍作官方 Server 观察，不改主榜 | https://github.com/googleapis/mcp-toolbox |
| yusufkaraaslan/Skill_Seekers | 15,502 | MIT | 文档站/GitHub/PDF → Claude Skill；Δ=+81。最新正式版仍为 **v3.11.0**。本窗口 `development` 默认分支只合并了赞助列表刷新（[#515](https://github.com/yusufkaraaslan/Skill_Seekers/pull/515)），约 **2026-12-08 00:05 Asia/Shanghai** | https://github.com/yusufkaraaslan/Skill_Seekers |
| Ryze-AI-Adgent/open-seo-mcp-claude-skills | 11,783 | MIT | Δ=+118，明显慢于上期的 +952。本窗口默认分支无新提交（最近推送仍约 **2026-12-03 08:16 Asia/Shanghai**）。继续观察、不入主榜 | https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills |
| mobile-next/mobile-mcp | 11,331 | Apache-2.0 | 移动端 MCP；Δ=+180。最新 **1.0.22**（约 **2026-12-13 02:06 Asia/Shanghai**）：新增 `mobile_fill_text`（替换或清空当前焦点文本，[#587](https://github.com/mobile-next/mobile-mcp/pull/587)）；包装包可用 `MOBILEMCP_SERVER_NAME` / `MOBILEMCP_PACKAGE_NAME` 改名；`mobilewright` **1.1.0** / mobilecli **1.0.27**；iOS 最低版本改为 15 并支持 iOS 27；Android 录屏与串流可同时进行。仓库最近推送约 **2026-12-13 01:57 Asia/Shanghai** | https://github.com/mobile-next/mobile-mcp |
| mcp-use/mcp-use | 11,073 | MIT | 全栈 MCP 框架；Δ=+16。可见正式版 **2.13.3**（约 **2026-12-12 05:21 Asia/Shanghai**），发布说明只有一行。同刻 `create-mcp-use-app@2.2.0` 增加 payments 模板（Lane 结账 + Better Auth；模板 id 为 `lane-payments`） | https://github.com/mcp-use/mcp-use |
| awslabs/mcp | 10,024 | Apache-2.0 | AWS 官方开源 MCP Servers 合集；Δ=+27。GitHub Releases 最新标签 **2026.12.20261209191324**（约 **2026-12-10 09:37 Asia/Shanghai**），把上期已在主分支见到的 Postgres SQL 解析器与 EKS CloudWatch `filter_pattern` 收进发布，并让 document-loader 拒绝类型不符的文件。标签之后主分支还有：MySQL 要求 `asyncmy>=0.2.12`（CVE-2025-65896，[#5297](https://github.com/awslabs/mcp/pull/5297)）、收紧 Postgres 凭据选择（[#5248](https://github.com/awslabs/mcp/pull/5248)）、S3 Tables 不再记录工具参数（[#5261](https://github.com/awslabs/mcp/pull/5261)）、Timestream Flux 用 InfluxDB 解析器校验（[#5208](https://github.com/awslabs/mcp/pull/5208)）。最近推送约 **2026-12-13 04:00 Asia/Shanghai** | https://github.com/awslabs/mcp |
| firecrawl/firecrawl-mcp-server | 8,063 | MIT | Firecrawl 官方爬取/搜索 MCP；Δ=+55。主分支 `package.json` 版本为 **3.43.1**（版本提交约 **2026-12-11 03:22 Asia/Shanghai**）；GitHub Releases 页最新标签仍为 **v3.36.1**，请以包版本/主分支为准。本窗口 research 会回传 API 的拒识消息与代码；Alexandria 批量上限提到 20。Creator Vault 的归因与用量控制曾合入（[#820](https://github.com/firecrawl/firecrawl-mcp-server/pull/820)）后被 revert（[#825](https://github.com/firecrawl/firecrawl-mcp-server/pull/825)）。最近推送约 **2026-12-14 09:10 Asia/Shanghai** | https://github.com/firecrawl/firecrawl-mcp-server |
| BrowserMCP/mcp | 7,483 | Apache-2.0 | 控制本机浏览器的 MCP；Δ=+29；最近推送仍约 2026-11-13 00:35 Asia/Shanghai | https://github.com/BrowserMCP/mcp |
| google/elephant-goldfish-model | 27,049 | Apache-2.0 | Google 官方开源的 Agent 设计/评审插件（带 agent-skills topic）。Δ=+1,541。本窗口可见 `/egm` 用于选择或恢复工作流，以及子 agent 不可用时展示安装链接。垂直插件/skill 包，不入主榜。最近推送约 **2026-12-14 09:16 Asia/Shanghai** | https://github.com/google/elephant-goldfish-model |
| google-labs-code/stitch-skills | 17,994 | Apache-2.0 | 与 Stitch MCP 配合的 Agent Skills 库。Δ=+1,018。本窗口文档改用 camelCase 的 V2 MCP 参数名（`projectId`、`sourceUri` 等），并为 stitch-utilities 插件补上 displayName、logo 与 suggestedPrompts。垂直 skill 包，不入主榜。最近推送约 **2026-12-12 08:25 Asia/Shanghai** | https://github.com/google-labs-code/stitch-skills |
| QianjieTech/Open-ClaudeSkill | 46 | Apache-2.0 | Skills→任意 MCP Client；最近推送停留在 2025-11，偏静 | https://github.com/QianjieTech/Open-ClaudeSkill |
| aviddiviner/skillsmcp | 27 | MIT | Skills MCP 暴露；最近推送约 2026-04-08，偏静 | https://github.com/aviddiviner/skillsmcp |
| olaservo/skilljack-mcp | 22 | MIT | Skills↔MCP 桥；最新正式版仍为 **0.15.2**。仓库 `pushed_at` 约 **2026-12-13 07:42 Asia/Shanghai**，默认分支在本窗口未见新提交 | https://github.com/olaservo/skilljack-mcp |
| sohutv/agent-skills-mcp | 11 | Apache-2.0 | 规范对齐的 Skills MCP；仍偏静（最近推送约 2026-01-20） | https://github.com/sohutv/agent-skills-mcp |

> **星数异常备忘（已核实但不入榜）**：本周检索仍可见大量高星单仓 Skill / harness / 垂直包，例如 `thedotmack/claude-mem`（**122,818**，Apache-2.0，Δ=+801）、`paperclipai/paperclip`（**121,607**，MIT，open issues 约 6,913，Δ=+1,612）、`tt-a1i/archify`（**109,676**，Apache-2.0，Δ=+5,086）、`Egonex-AI/Understand-Anything`（**96,342**，MIT，Δ=+678）。更宽泛的 `topic:agent-skills` 还出现星数异常偏高的条目（如 `morluto/rea` **498,445** 星，Δ=+6,987）。它们超出本刊「基础设施 / 标准 / MCP Server / Skills↔MCP 桥接」主榜口径；部分增长曲线与 issue 体量仍需警惕刷星。后续仅当其沉淀为清晰的 Skills 标准基建 / MCP 桥 / 官方级 Server 时再评估。

> 检索备忘：`topic:claude-skills` / `topic:agent-skills` / `topic:mcp-server` 会混入垂直 skill 商店、营销 skill 包、工作流平台与 awesome 列表；本刊只保留可二次开发的 Skills/MCP 相关仓，并逐仓 `get_repository` 核实 Stars 与许可证。

---

## Top 3 Demo 说明

> 对应榜单 **#1 / #2 / #5**（#3/#4 为目录/合集，交互 demo 价值较低；改用同属「单仓产品」且热度极高的 Context7）。  
> Top3 与 W50 相同，故**更新既有静态页 footer 为 W51**并微调星数与版本文案：`demos/demo-01-agent-skills.html`、`demo-02-browser-use.html`、`demo-03-context7.html`。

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

**二次开发要点**：实现「目录扫描 → 元数据索引 → 按需读全文」三层即可兼容 Claude Code / Cursor 等；不要在 initialize 时把所有 `SKILL.md` 塞进 system prompt。安装第三方 skill 前可先过 SkillSpector（正式版仍为 v2.13.9；主分支另有尚未发版的 Pi 报告路径修复）。规范仓已连续四周无新提交；官方示范仓本窗口也没有新提交。MCP TS SDK 已到 **v2.5.0**，Skills 扩展规范仓仍是预发布 **v0.1.0**。Office skill 仍以目录内 `LICENSE.txt` 为准。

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

**二次开发要点**：本地用 `uvx --from 'browser-use[cli]' browser-use --mcp`；云端走带 API Key 的 HTTP MCP。MCP 负责「手」，Skills 可另附「怎么测登录流」等规程。本周可对照 browser-use **1.0.12**（高亮走 DevTools overlay，`browser-harness` 0.1.16）；主分支随后还给 Gemini 请求加了 user-agent，建议跟踪下一标签。Playwright MCP 已发 **v0.0.87**（快照修订、网络路由、扩展会话恢复；浏览器默认不再自动共享）。Chrome DevTools MCP 已发 **v1.16.0**。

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

**二次开发要点**：先 `resolve-library-id` 再 `query-docs`；**库版本为独立入参**（`query-docs` 的 `version` / `ctx7 docs --tag`），不要再指望 `resolve-library-id` 返回版本列表。`@upstash/context7-mcp@4.9.9` 会把工具调用 `_meta` 中的会话 ID 交给 API；4.9.7 起「何时该调用」的说明是 stdio / 自托管的默认值，4.9.8 另给 Antigravity 加了 `alwaysLoad`。CLI 可升到 **ctx7@0.13.3** 以走企业代理。配置里未展开的 `${CONTEXT7_API_KEY}` 仍会被当作无 Key。

---

## 二次开发速查

| 目标 | 建议起点 | 许可证友好度 |
|------|----------|--------------|
| 实现 / 扩展 Skills 规范 | `agentskills/agentskills`（AAIF / LF Projects 系列项目；已连续四周规范仓无新提交）。扩展线对照 `modelcontextprotocol/ext-skills` v0.1.0（仍为预发布） | Apache-2.0 ✅ |
| 抄示范 skill（含文档编辑类） | `anthropics/skills` 各目录（Office skill 为 Apache-2.0；本窗口示范仓无新提交） | 分目录核对 ⚠️（根目录仍无 SPDX） |
| 写 MCP Server（TS） | 官方 `typescript-sdk` **v2.5.0**（extensions / 可选 OpenTelemetry；`structuredContent` 行为有变）+ 官方 servers v2.8.0；`repomix` v1.19.0 已在更早的 SDK v2 上，本窗口尚未跟进 2.5.0 | 分目录核对 ⚠️（SDK 仓库级 SPDX 为 NOASSERTION） |
| 安装前扫描第三方 skill | `NVIDIA/SkillSpector`（正式版仍为 v2.13.9；主分支有未发版的 Pi 报告路径修复） | Apache-2.0 ✅ |
| 文档→Skill 生成 | `Skill_Seekers`（正式版仍为 **v3.11.0**；本窗口仅刷新赞助列表） | MIT ✅ |
| Skills → 任意 MCP Client | `skilljack-mcp` / `Open-ClaudeSkill` / `skillsmcp`；亦可对照 Context7 4.9.9 与仍为预发布的 ext-skills | MIT / Apache ✅ |
| 编码 Agent 默认三件套 | Context7（**@upstash/context7-mcp@4.9.9**）+ GitHub MCP（**v2.3.0**，主分支已有 automation 与 planning 工具，尚未发版）+ Playwright MCP（**v0.0.87**） | MIT / MIT / Apache ✅ |
| 浏览器 Agent | browser-use **1.0.12** 或 Playwright MCP v0.0.87；调试可叠加 Chrome DevTools MCP **v1.16.0** | MIT / Apache ✅ |
| 仓库级上下文打包 | repomix `--mcp`（v1.19.0 起 SDK v2；本窗口无新版本） | MIT ✅ |
| 官方参考 Server | 先读 git 的信任模型变化，再升级到 **v2.8.0** 对应包版本 | 分目录核对 ⚠️ |
| 云厂商 MCP 起步 | `awslabs/mcp`；数据库场景可对照 `googleapis/mcp-toolbox` **v1.20.0**（其后主分支还有 skills/Web 加固，跟踪下一标签） | Apache-2.0 ✅ |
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
      "args": ["-y", "@playwright/mcp@0.0.87"]
    },
    "skilljack": {
      "command": "npx",
      "args": ["-y", "@skilljack/mcp", "/path/to/skills"]
    }
  }
}
```

> 使用官方参考 Server 时，请按 v2.8.0 升级：`mcp-server-fetch` 与 `mcp-server-git` 用 **2026.12.11**，filesystem 用 **2.4.3**，`mcp-server-time` 仍为 **2026.12.5**，memory 仍为 **2.2.3**，everything 仍为 **2.4.1**，sequential-thinking 仍为 **2.2.1**。若仍停留在日期版本，filesystem 需显式安装 `2.4.3`。**git 2026.12.11 不再加固恶意仓库**：只把它指向你信任的仓库；`git_merge` / `git_checkout` 现在与普通 git 一样可能改掉工作区里被忽略或属于 submodule 的文件。memory 若仍是上期的 2.2.3，`MEMORY_FILE_PATH` 所在目录不存在时，读工具会报错而不再返回空图。

---

## 数据与方法

1. **检索**：cursor-github `search_repositories`（`topic:claude-skills stars:>200`、`topic:agent-skills stars:>500`、`topic:mcp-server stars:>2000`，以及 `org:modelcontextprotocol` 下与 skills 相关的仓库）+ 对 W50 主榜/附录与候选仓逐一 `get_repository` 核实 `stargazers_count`、`license.spdx_id`、`pushed_at`；有近期推送的仓辅以 `list_releases` / `get_release_by_tag` / `list_commits`（窗口起点约 2026-12-07T01:30:00Z，即上期调研时刻之后）。Serena 另读了根目录许可说明。  
2. **本机 `gh`**：box 上 `gh` 未鉴权；调研走 MCP 鉴权账户（gaojiang818）。推送见仓库 commit。  
3. **时间**：API 的 `pushed_at` / `published_at` / commit 时间为 UTC，文中已换算为 **Asia/Shanghai**。  
4. **不做的事**：不伪造 star；不对未开源/混合许可部分做「可自由二次开发」承诺；不对疑似刷星的病毒式 Skill 包机械入榜。不改写或关闭仍未合并的 W45 / W47 / W48 / W49 / W50 PR。

---

## 下期预告

- 继续跟踪 Agent Skills 在 **AAIF / LF Projects** 治理下的规范修订（规范仓已连续四周无新提交）。`modelcontextprotocol/ext-skills` 仍停在预发布 **v0.1.0**；Context7 4.9.7–4.9.9 继续在产品侧使用 skills / `alwaysLoad`，但不是规范仓发版  
- `typescript-sdk` **v2.5.0** 的 extensions、OpenTelemetry，以及「无 `content` 的 `structuredContent` 会补文本」是否被 `repomix` 等已迁 v2 的 Server 跟进  
- SkillSpector 与规范仓的星差（现约 1,522），以及主分支上 Pi 报告路径修复何时变成 2.13.9 之后的版本  
- 官方参考 Server 在 v2.8.0 之后的公告，尤其是已经按 v2.4–v2.7 恶意仓库加固来部署 `mcp-server-git` 的用户  
- 观察 Chrome DevTools MCP 是否继续逼近 Context7（星差约 2,794）；`oraios/serena` 仅在许可表述更清晰、或主应用改为宽松许可后再评估入榜  
- 对病毒式 Skill 仓保持旁观：只记备忘，不进主榜，除非出现标准/协议层贡献

---

*第 8 期完 · 2026-W51*
