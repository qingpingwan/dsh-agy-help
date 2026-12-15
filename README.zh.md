# dsh-agy-help

[English](README.md)

让 **Google Antigravity（agy CLI）一侧与 `dsh-rewind` 保持同步**，并提供一个
集中查看、清理 agy 对话存储的地方。

## 从 GitHub 直接安装（推荐）

无需克隆仓库、无需本地路径，直接从本仓库安装。

**方式 A — 图形界面：** 在 DSH Web UI 打开 **设置 → 插件 → 添加插件**，输入：

```
github:qingpingwan/dsh-agy-help
```

**方式 B — Agent / 工具：** 在有 `plugin_manager` 工具的会话中，以
`install_bundle`、target 为 `github:qingpingwan/dsh-agy-help` 安装。

**方式 C — 命令行：**

```
dsh plugin --profile web add github:qingpingwan/dsh-agy-help
```

固定到某个提交（便于复现）：

```
github:qingpingwan/dsh-agy-help#<完整-commit-sha>
```

后续更新：**插件 → dsh-agy-help → 更新**（固定提交的安装则更新为
新提交的 `github:qingpingwan/dsh-agy-help#<sha>` spec）。
卸载：**插件 → dsh-agy-help → 移除**。

环境要求：

- Node ≥ 24（使用内置 `node:sqlite` 与 `node:zlib` 的 zstd —— 零运行时
  npm 依赖）。
- 回退同步功能需要 `dsh-rewind-plugin` + `dsh-agy-link`；设置页与
  「复制对话历史」可独立工作（设置页只需磁盘上存在 agy CLI 即可列出对话）。
- 如果之前用 `link:` 本地目录装过，请先移除本地副本 —— DSH 不允许在
  已安装的包上直接覆盖安装。

## 解决的问题

`dsh-rewind` 只回退 DSH 会话表面，而 `dsh-agy-link` 在
`~/.dsh/agy-link/sessions.json` 中保留着指向 agy CLI 对话的绑定。回退之后
agy 一侧仍然记得被撤销的轮次，模型可能引用你已经收回的对话 —— 而且旧的
agy 对话存储会在磁盘上无限堆积。

## 功能

### 1. 回退同步（Host）
- 监听每个会话的实时事件流，捕捉 **dsh-rewind 标记**
  （`data.source.kind === 'dsh-rewind'` 的 `user/message` 事件，由
  `dsh-rewind-plugin` 写入）。
- 每收到一个标记，就**删除该会话的 agy-link 绑定与分叉记录**，然后
  **删除底层 agy 对话存储**（主对话 + 所有分叉分支），不留下孤儿
  `.db` 文件，agy 一侧也不会再重放被撤销的轮次。
- 删除优先走 agy CLI（`agy conversations clean -y <id…>`），由 CLI 自己的
  保护机制（presence 锁、父子级联）把关；删除后重新 list 验证。仍然存在的
  条目回退为直接存储扫描：按文件名或 `trajectory_meta.cascade_id` 匹配，
  连同 `-wal`/`-shm` 侧文件、`brain/<id>/`、`annotations/<id>.pbtxt` 一并
  移除，并修剪元数据缓存。
- 活跃对话（持有 `presence/<id>.lock`）永远不会被删除。
- 下一次 agy 轮次将开启**全新对话**，agy-link 的历史转移会把回退后的
  DSH 表面喂给它。

### 2. 「Agy 助手」设置页（Client）
页面顶部有**两个标签页**，可切换：

- **设置** —— 下方全部插件设置项（含复制选项）。
- **对话历史** —— **按工作区目录分组列出所有已保存的 agy 对话**：
  - 单条删除与勾选批量删除，
  - **孤儿**清理条：不再绑定任何 DSH 会话的存储可一键删除，
  - 已绑定 / 已锁定徽章、工作区过滤、手动刷新。

所有按钮颜色均遵循官方设计令牌，浅色与深色模式下均可正常阅读。

### 3. 「复制对话历史」右键操作（Client）
每个 DSH 会话（会话行 + 会话头部）的右键菜单都有 **复制对话历史**。
它把会话转录渲染成一段可移植的 prompt，可直接交给任何其它 agent 作为
参考上下文。有两种复制方式（`copyMode`）：

- **文本（text）** —— 把完整转录文本复制到剪贴板（除非开启
  `copyNoTruncate`，否则受长度上限约束）。
- **文件（file）** —— 把转录保存为一个 Markdown 文件（**永不截断**），
  存到 `copySaveDir`（默认 `~/.dsh/agy-help/transcripts/`），并把**文件
  路径**复制到剪贴板；这样即使是超大会话，也能以文件引用的形式交给其它
  agent，完全不必担心文本截断。

渲染格式：
- 开头是一段简短说明 + ```` ```conversation-history ```` 围栏，内含
  `session:` / `title:` / `workspace:` 元数据，
- 依次输出 `[user]`、`<thinking>…</thinking>`（可用 `copyIncludeThinking`
  开关）、`[assistant]`、`[tool-call]`（格式化 JSON 参数）、`[tool-result]`
  记录（可用 `copyIncludeToolCalls` 开关），
- 依据每个回退标记的 `sourceEventSeqs` **遮蔽被回退的事件**（同时支持
  热路径的平铺数字与冷读的 `[start,end]` 区间编码），并渲染显式的
  `[rewind]` 分隔行，
- 以 ```` ```end-of-history ```` 与后续使用说明收尾，
- 按块与整体 `copyMaxChars` 预算截断 —— 开启 `copyNoTruncate`（文本模式）
  或文件模式时完全跳过截断。

优先读取活动会话（`session.snapshotEvents()`），否则冷读磁盘上的
JSONL/zstd 会话日志。

## 设置项

存储于 `~/.dsh/agy-help/settings.json`，可在设置页中编辑。

| 键 | 默认值 | 含义 |
| --- | --- | --- |
| `deleteOnRewind` | `true` | 收到回退标记时删除 agy 存储。 |
| `orphanCleanupOnStart` | `false` | 启动时删除孤儿存储（不再绑定任何会话的已保存对话）。 |
| `listTimeoutMs` | `20000` | `agy conversations list` 超时（2000–120000）。 |
| `deleteTimeoutMs` | `30000` | `agy conversations clean` 超时（2000–300000）。 |
| `copyMode` | `'text'` | `text` 复制转录文本；`file` 保存为文件并复制文件路径。 |
| `copySaveDir` | `''` | 文件模式的保存目录；留空 = `~/.dsh/agy-help/transcripts/`。 |
| `copyNoTruncate` | `false` | 文本模式忽略所有长度上限，复制全部内容。 |
| `copyIncludeToolCalls` | `true` | 包含 `[tool-call]` / `[tool-result]` 记录。 |
| `copyIncludeThinking` | `true` | 复制的转录中包含 `<thinking>` 块。 |
| `copyMaxChars` | `400000` | 整体字符预算（10000–8000000）；文件模式或开启 `copyNoTruncate` 时忽略。 |
| `agyHomeOverride` | `''` | 强制指定 antigravity-cli 数据根目录。 |
| `agyBinOverride` | `''` | 强制指定 `agy` 可执行文件路径。 |

## HTTP API（Host）

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/dsh-agy-help/v1/state` | 设置 + 按工作区分组的对话 + 孤儿列表 + `defaultCopyDir`。 |
| POST | `/api/dsh-agy-help/v1/settings` | 持久化（钳制后的）设置。 |
| POST | `/api/dsh-agy-help/v1/delete` | 按 `{ids:[…]}` 删除对话（先修剪绑定/分叉）。 |
| POST | `/api/dsh-agy-help/v1/copy` | `{sessionId}` → 按 `copyMode` 返回 `{mode:'text',text}` 或 `{mode:'file',path}`。 |
| GET | `/api/dsh-agy-help/v1/transcript?sessionId=…` | 渲染后的转录 prompt（text/plain），遵循复制设置。 |

## 本地开发安装

```
dsh plugin --profile web add <本目录路径>
```

## 测试

```
node --test test/plugin.test.mjs
```