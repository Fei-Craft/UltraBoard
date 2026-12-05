# UltraBoard 设计文档

- 状态：设计稿 v2（2026-12-05）
- 交互原型：[`prototype/index.html`](../prototype/index.html)（下载后用浏览器打开；跟随系统明暗，地址后加 `#dark` 可强制暗色）

## 决定记录

| 时间 | 事项 | 结论 |
|---|---|---|
| 2026-12-05 17:25 | 放哪 | 新建独立公开仓 `Fei-Craft/UltraBoard`（Apache-2.0）。DS Bot 只把它收录成插件 |
| 2026-12-05 17:25 | 「通过」的含义 | 等于给原会话发项目约定的放行话术（例如「行」）。原会话照常走审查和必检，台子不替它合 PR |
| 2026-12-05 17:25 | 形态 | 本地独立面板 + 每个 agent 一层插件，两者都要。面向所有人开源，不绑定任何个人的本机工作流 |
| 2026-12-05 17:25 | 页面 | v1 太乱、按钮太多。v2 只留「看 → 圈 → 定」主线，其它收起；加 PR 状态 |

## 0. 一句话

Agent 把改动「交到台上」。台子保管预览、直接演示改动。人在一个面板里连续看、圈元素写意见、一键「通过 / 需改 / 否决」。意见自动回到原会话。

## 1. 要解决的问题（按根因）

| 现在的痛 | 根因 | UltraBoard 的解法 |
|---|---|---|
| 10 个改动要让 agent 起 10 次预览、发 10 次消息 | 预览由各 agent 会话自己持有，验收入口散在各会话 | 统一队列。预览归台子管，不归会话管 |
| 预览挂久了失效，要重起 | 预览是一个活进程 + URL，绑在会话进程树和 worktree 上 | 存「怎么起」的配方，锁定 commit。点开即唤醒；worktree 没了按 commit 自建 |
| 打开后要自己点到改动处 | 「改动在哪、怎么到达」只在 agent 脑子里 | agent 提交演示步骤和焦点。台子自动回放到改动态，并在提交时先自检 |
| 反馈要手写、描述元素很费劲 | 没有定位工具 | 圈选元素，自动附选择器、截图、样式、变体、到达路径 |
| 反馈回不到对应会话 | 提交时没有登记回投地址 | 提交即登记回投地址，按宿主能力送回，送达可见 |
| 看不到 PR 走到哪了 | 验收和 PR 状态在两个地方 | 每项直接显示检查、审查、合并三行状态，通过后一直跟到合并 |

## 2. 形态：本地面板 + 各 agent 插件

两者不是二选一：

- **本地面板（核心）**：一个本机常驻程序。它管预览、存意见、显示验收台。所有 agent 都接到它上面。
- **插件（接线）**：每个 agent 平台一层薄插件。插件做两件事：让 agent 能「提交验收」；把你的结论送回这个 agent 的原会话。

没有专属插件的 agent，也能通过 MCP 接进来提交和收结论（见第 9 节）。插件只是让体验更好（比如不用 agent 挂着等）。

DS Bot 是第一个、接得最深的宿主：插件直接内嵌验收台、直接把意见写进 Bot 对话。

## 3. 总体架构

```
  Agent 会话（DS Bot / DSH / Claude Code / Codex / Devin / Antigravity / 其它 MCP 客户端）
        │ ① ub_submit（插件工具 / MCP / CLI）
        ▼
┌──────────── UltraBoard 核心（本机常驻，脱离任何会话）────────────┐
│ 验收库（SQLite + 快照文件）  预览管家（起 / 唤醒 / 休眠 / 按 commit 自建）│
│ 反向代理 + 注入圈选脚本      演示回放与自检（无头 Chromium）            │
│ PR 状态同步（GitHub）        MCP 服务   Web 验收台   回投路由            │
└──────────────────────────────────────────────────────────────┘
        │ ② 人在验收台看、圈、定（DS Bot 内嵌 / 独立网页 / 手机）
        ▼
  ③ 送回原会话：等结论（所有 MCP agent 通用）→ 平台推送（插件）→ PR 评论 / 一键复制
```

## 4. 提交契约（Agent → 台子）

### 4.1 工具

| 工具 | 作用 |
|---|---|
| `ub_submit` | 新建验收项，或给已有项交新版本 |
| `ub_wait` | 挂着等这一项的结论；结论到了作为返回值回来（见 9.1） |
| `ub_reply` | 回复某条意见（「已改：…」），可附新截图 |
| `ub_inbox` | 拉取发给自己的未处理结论和意见 |
| `ub_status` | 查某项状态和送达情况 |
| `ub_withdraw` | 撤回 |

同一套工具三种入口：插件注册的原生工具、MCP、CLI `ub submit`（自动化工作流和脚本用）。

### 4.2 提交内容示例

```json
{
  "project": "Fei-Craft/DS-Bot",
  "title": "灵动岛加暂停按钮",
  "summary": "运行中的 Bot 可在灵动岛一键暂停，再点恢复",
  "points": [
    { "text": "新增暂停按钮", "selector": ".bt-island [data-act=pause]" },
    { "text": "暂停后头像徽标变琥珀色" }
  ],
  "ref": { "pr": 3120, "branch": "feat/island-pause", "commit": "a1b2c3d", "base": "dev" },
  "recipe": { "kind": "command", "cwd": "<worktree>/app", "cmd": "npm run preview -- --port $PORT", "ready": "/" },
  "demo": {
    "route": "/#/bot/fei",
    "setup": { "theme": "dark", "locale": "zh-CN", "viewport": "1280x800" },
    "steps": [{ "click": "[data-bot=fei]" }, { "waitFor": ".bt-island[data-state=running]" }],
    "matrix": { "theme": ["light", "dark"], "locale": ["zh-CN", "en"], "viewport": ["1280x800", "390x844"] }
  },
  "baseline": { "commit": "origin/dev" },
  "replyTo": "auto"
}
```

- `points` 合并了「要看的元素」和「验收要点」：带 `selector` 的会在预览里高亮。
- `replyTo: "auto"` 由插件填。没有插件时为空，靠 `ub_wait` 送回（见 9.1）。

### 4.3 预览配方

| `kind` | 用途 | 台子怎么起 |
|---|---|---|
| `command` | 任意 dev server | `cmd` + `cwd` + `env` + 就绪探测 |
| `static` | 已构建产物目录 | 台子直接托管 |
| `url` | 已部署的预览或 staging | 只代理，不起进程 |
| `snapshot` | 只能截图或录屏的改动（桌面壳专属、iOS 模拟器、原生弹窗） | 只看图，写整体意见 |
| 项目驱动 | 项目自带的预览脚本（例如 DS Bot 的 `dsbot-web`：隔离数据目录、mock 模型） | 项目在仓里放一个驱动文件，台子调用 |

### 4.4 提交即自检（台子自己做，不信口述）

1. 起预览 → 回放演示 → 检查每个焦点元素可见。
2. 按矩阵截全套快照（主题 × 语言 × 视口，2× 像素），同时截基线。
3. 任一步失败：项标「演示没跑通」，原因和日志尾自动送回 agent，不进待验收。

## 5. 预览不再失效

- **存配方，不存 URL。** `commit` 锁定版本。
- **点开即醒。** 健康就直接显示；不健康就唤醒，界面只显示一行「正在唤醒预览」。
- **预热。** 看当前项时，预热队列下一项。
- **休眠可见、不丢。** 闲置 30 分钟进入休眠（停进程，配方和快照都在），点开自动唤醒。可设「不休眠」。
- **worktree 没了也能起。** 台子按 `commit` 在自己的缓存区建只读 worktree，再跑项目自带的装依赖步骤。
- **进程归属。** 核心脱离进程树，与任何 agent 会话无关。只关自己记录的 PID。
- **兜底。** 实在起不来，显示提交时的快照，仍可写意见和下结论。

## 6. 直接展示改动

- **打开即回放。** 自动执行演示步骤，停在改动态。焦点元素描边 2.6 秒后淡出，不挡视线；鼠标移到右侧「要点」上再次高亮。
- **对比。** 一个「对比」按钮切到改之前（基线 = base commit 或上一版本）；按住空格临时看之前，松开回来。
- **变体。** 一个下拉，里面是自检快照的缩略图网格（明 / 暗、中 / 英、桌面 / 手机），点哪个切哪个。

## 7. 圈选评论

- **不改被测应用。** 台子用反向代理把每项挂在独立 origin（`http://<item>.ub.localhost:<port>/`，互不串 cookie 和存储），在 HTML 响应里注入圈选脚本。
- **两种意见：** 元素意见（点「评论」或按 `C`，悬停描边，点选后就地写）；整体意见（右侧输入框直接写，回车添加）。
- **自动附带：** 稳定选择器、元素名称（如「按钮『暂停』」）、文字、位置尺寸、关键计算样式、当前变体、到达该状态的操作序列、元素截图；有源码映射时附 `文件:行`。界面上只显示元素名称和变体，其余都放进送回 agent 的消息里。
- **先草稿，后一起发。** 意见先攒着，点「需改」时一起送，避免每条都打断 agent。

## 8. 结论与来回

状态：`待验收 → 改进中 → 待验收（v2）→ … → 合并中 → 已合并`，或 `已否决`，另有 `演示没跑通（已退回）`。

- **通过：** 给原会话发放行消息（话术可在项目设置里配，例如「行（UltraBoard 验收通过 · #12 v2）」）。合不合由项目自己的规则决定；台子本身不碰 git 远端。通过后这一项进「跟进中」，跟着 PR 状态直到合并。
- **需改：** 带全部未解决的意见送回。agent 修完再 `ub_submit` 同一项，得到新版本。
- **复审只看增量：** 新版本打开时，上一版的意见带着 agent 的回复显示在列表里，人点勾标「已解决」。
- **否决：** 写一句原因即可。agent 收到后关 PR 或停工。
- **键盘：** `J / K` 上下项，`C` 圈选，按住空格看之前，`A` 通过，`R` 需改，`X` 否决。

## 9. 送回原会话

### 9.1 通用路线：等结论（所有支持 MCP 的 agent）

agent 提交后调用 `ub_wait(itemId)`。这个工具一直挂着，直到你下结论；结论和意见作为工具返回值，直接回到 agent 的同一个会话、同一轮里。

- 不依赖任何平台的推送能力，所以 Claude Code、Codex、Devin、Antigravity、Cursor 等只要支持 MCP 就能用。
- 宿主对工具调用有超时：`ub_wait` 每隔几分钟先返回一次「还在等」，agent 按 Skill 里的规则接着调用；同时持续发 MCP 进度通知，支持的宿主会因此不超时。
- 代价：这期间 agent 的这一轮一直开着。适合「一个会话一个改动」的自动化工作流。

### 9.2 升级路线：平台推送（装了插件后）

agent 提交完就能去干别的；结论来了，插件把它推进原会话：

| 宿主 | 推送方式 |
|---|---|
| DS Bot / DSH | 插件直接写入该 Bot 对话并触发一轮；Bot 正忙就排进它的待办 |
| Claude Code | channel 推进正在跑的会话（`notifications/claude/channel`，研究预览）；没开 channel 时用 `Stop` 钩子在回合结束时取 |
| Codex | 会话由 app-server 持有时（Codex App、第三方客户端）用 `turn/start` 追加一轮；命令行里用钩子取 |
| Devin 云 | 官方 API `POST /v1/sessions/{id}/message`（v3 可唤醒已休眠会话） |
| 通过 ACP 跑的 agent（Antigravity、Devin 本地等） | 由持有该会话的 ACP 客户端注入；客户端没接插件时退回 9.1 |

### 9.3 兜底

- 发成 GitHub PR 评审评论，盯 PR 的 agent 都会接。
- 「复制给会话」一键复制 Markdown + 截图，手动贴到任何地方。

### 9.4 送达可见

每次送回都显示「已送回 / 对方已收到 / 未送达（原因 + 重试 / 换兜底）」。消息里是人读的 Markdown、截图附件，加一段机器可读的 JSON（项号、版本、每条意见的选择器和操作序列）。

## 10. 界面（v2）

原则：只留「看 → 圈 → 定」主线，其它收起。一屏里只有一个主按钮（通过）。

- **左栏（256px）：队列。** 三段：待验收（展开）、跟进中、已完成（默认收起）。每行两行字：标题；`agent · #PR · 时间`。检查失败、有冲突时这里直接标红字，不用点开就知道。新版本有一个小蓝点。
- **中间：预览。** 预览占满。下方一个浮动胶囊，只有四个入口：评论、对比、变体（下拉里是快照网格）、更多（重放演示 / 新标签打开 / 复制给会话 / 预览日志）。预览被唤醒时只显示一行字。
- **右栏（320px）：详情。** 自上而下：标题和一句话说明 → 要点 → PR 状态 → 意见。底部固定：左边是弱化的「否决」文字按钮，右边是「需改 N」和「通过」。
- **PR 状态三行：** 检查（如 `16/16 通过`、`运行中 9/16`、`2 项失败`）、审查（已通过 / 待审查 / 要求修改）、合并（等你验收 / 有冲突 / 合并中 / 已合并 / 已关闭），每行一个状态点。另显示分支和草稿标记，右上角链接到 GitHub。
- **主题：** 跟随系统明暗，不放切换按钮。
- **DS Bot 内的入口：** 灵动岛或侧栏角标「待验收 3」打开全屏验收台（`shell.overlay`）；右侧面板「验收」标签（`sidebar.right.pane.tab`）；Bot 提交时对话里出现验收卡（复用 `ViewCard`，`conversation.chat.node`）。

## 11. PR 状态同步

- 数据来自 GitHub：检查汇总、审查结论、能否合并、草稿、标签、开 / 合 / 关。
- 获取方式：优先复用本机 `gh` 登录态（`gh pr view --json statusCheckRollup,reviewDecision,mergeable,isDraft,labels,state`）；没有 `gh` 时用用户填的令牌走 GitHub API。
- 刷新：打开某项时立即刷新；后台对未结束的项每分钟轮询；有 PR 事件推送的环境可改用 webhook。
- 审查结论除 GitHub 的 review，还读项目自己的审查标签（如 `review/approved`），在设置里配。

## 12. 数据与安全

- **存储：** `~/.ultraboard/`（可用 `UB_HOME` 覆盖），与任何宿主的数据目录分离。
- **网络：** 只监听 `127.0.0.1`，访问令牌鉴权；每项预览独立 origin；注入脚本只在台子代理下生效。
- **配方里的命令就是执行代码：** 只接受已登记宿主的提交；某项目第一次出现新命令时，在台子上显示命令，人确认一次。
- **回投用的密钥**（如 Devin API Key、GitHub 令牌）：DS Bot 模式下存 DS Bot 密钥（Secrets）；独立模式存系统钥匙串。

## 13. 代码组织与实现顺序

公开仓 `Fei-Craft/UltraBoard`（Apache-2.0），npm 包 `ultraboard`：

```
packages/core       常驻进程、存储、预览管家、代理、回放自检、PR 同步、回投路由
packages/web        验收台界面
packages/inspector  注入的圈选脚本
packages/mcp        MCP 服务（stdio 垫片连核心）
hosts/dsbot         DS Bot 原生插件 + 界面插件（收录进 Fei-Craft/ds-bot-plugins）
hosts/claude-code  hosts/codex  hosts/devin  hosts/dsh
skills/ultraboard   教 agent 写好演示、配方和等结论的 Skill（各宿主共用）
prototype/          交互草图
```

同一个完整目标，按依赖排序实现，不砍功能：

1. 核心 + `command` / `static` / `url` 配方 + 验收台 + 圈选 + PR 状态 + `ub_wait`。这一步结束，任何 MCP agent 都能用。
2. DS Bot 插件（原生推送、内嵌验收台、对话里的验收卡）。
3. 提交自检、快照矩阵、对比、复审增量。
4. 其余宿主插件 + PR 评论兜底 + 一键复制。
5. 手机远程验收。

DS Bot 核心仓只补通用底座，不内嵌 UltraBoard 代码：

- 原生插件宿主对象加 `host.deliver({ botId, text, attachments })`：向某 Bot 对话投递消息并触发一轮。
- 插件工具调用时带上调用方 Bot 上下文（`botId`、`cwd`），供 `replyTo: auto` 使用。

## 14. 已验证 / 未验证

**已验证（macOS）：**

- 交互草图 v2 在 1440×900 下逐项点过：切换项、评论圈选并添加、整体意见、对比、变体网格、更多菜单、需改后自动跳下一项并在 6 秒后以新版本回到队列、通过后进「跟进中 → 已合并」、快照项、演示没跑通项；明暗两种主题；关键区域 2× 放大核查对齐与间距；控制台无报错。
- DS Bot 插件 SDK `defineBotPlugin` 与宿主对象（`registerTool`、`addSystemPrompt`、`pluginDataDir`、`onDispose`）：[DS Bot](https://github.com/Fei-Craft/DS-Bot) `ds-bot/src/host/plugins/{sdk,index}.js`。
- 界面插件槽位 `sidebar.right.pane.tab`、`conversation.chat.node`、`shell.overlay`：`docs/plugin-development.md` 4.5 节。
- 外部 API `POST /v1/bots/:id/messages` 与 `/mcp`：`ds-bot/src/host/api/`。
- CLI：`agy acp`、`devin acp / plugins / daemon`、`codex plugin / app-server` 子命令存在。
- 文档查证：Claude Code channels（研究预览）；Codex 插件可带钩子、app-server 用 `turn/start` 追加一轮；Devin 发消息 API。

**未验证：**

- 各宿主对长时间挂起的 MCP 工具调用的超时上限，以及进度通知能否续命（决定 `ub_wait` 每次挂多久）。
- 各宿主插件怎样拿到自身会话 ID（决定 `replyTo: auto` 能否全自动）。
- Codex 钩子能否把外部消息注入当前回合。
- 普通浏览器里元素截图的精度。
- 手机远程实时预览。

**参考：**
[Claude Code channels](https://code.claude.com/docs/en/channels) ·
[channels reference](https://code.claude.com/docs/en/channels-reference) ·
[Codex 插件构建](https://developers.openai.com/codex/plugins/build/) ·
[Codex hooks](https://developers.openai.com/codex/hooks) ·
[Codex App Server](https://developers.openai.com/codex/app-server) ·
[Devin 发消息 API](https://docs.devin.ai/api-reference/v1/sessions/send-a-message-to-an-existing-devin-session) ·
[Antigravity MCP 配置](https://codelabs.developers.google.com/google-workspace-mcp-antigravity?hl=en)
