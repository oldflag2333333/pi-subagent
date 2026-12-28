# Pi Subagent

[English](README.md) | 简体中文

> **本项目已停止维护。** 我已不再使用 Pi Subagent，暂无更新或修复问题的计划。欢迎 fork 后继续开发。

给 Pi 配置可复用的专用助手，用于代码审查、资料调研等任务。每个助手都在独立的 Herdr 标签页中工作，将结果发回主对话，不继承主对话的聊天记录。

一份 **profile（角色配置）** 定义助手的指令、工具，以及可选的技能和模型。你可以手动调用，也可以让主 Pi 自行委派任务。

## 安装

需要 **Node.js 22.19+**、**[Pi](https://pi.dev) 1.2.0+** 和 **Herdr**。自动识别运行环境：旧版使用 `herdr`；新版使用 `herdr-core`（Pi 需支持原生 OSC 7501 状态上报，已验证 1.6.0）。

在 **Herdr Desktop / herdr-core** 中，Sub 通过原生 `parent` 关系挂在 Main 下，显示在 Agents 侧栏主 Agent 的下方，不创建独立标签页、不抢焦点。点击 Sub 可查看或接管，也可将它固定为 pane。现有 profile、委派、talk、中断、关闭和持久会话恢复方式不变；关闭 Sub 不会关闭 Main 的标签页。旧版 Herdr 仍使用独立标签页。

新版 Sub 先在目标工作目录启动 herdr-core 配置的普通交互式 shell（与手动打开终端一致），再通过终端输入执行私有启动脚本。不使用 `shell -c` 绕过首次提示符，因此 direnv 等提示符钩子可自然加载项目环境；插件不包含 direnv/Nix 专用逻辑，不复制 Main 环境，也不修改用户授权。配置和加载结果遵循用户 shell 的正常行为。终端只输入经过转义的短脚本路径，Pi 参数与 Sub 通信凭据仍留在私有脚本内。

```bash
pi install npm:@oldflag2333333/pi-subagent
```

安装后重启 Pi，或执行 `/reload`。Pi Subagent 使用 Pi 已有的模型服务凭据，请先确认 Pi 能正常对话。

后续更新：

```bash
pi update npm:@oldflag2333333/pi-subagent
```

更新后同样需要重启 Pi 或执行 `/reload`。

## 快速上手：代码审查助手

Pi Subagent 不附带内置角色。先创建一个：

```bash
mkdir -p ~/.pi/agent/subagent/profiles/reviewer
```

将以下内容保存为 `~/.pi/agent/subagent/profiles/reviewer/config.json`：

```json
{
  "version": 1,
  "name": "reviewer",
  "description": "检查代码中的缺陷和测试遗漏，不修改文件。",
  "tools": ["read", "grep", "find", "ls"]
}
```

在同一目录下创建 `instructions.md`：

```markdown
检查指定代码中的缺陷、回归风险和测试遗漏。
不要修改文件。报告具体、可操作的问题，并附上文件路径和行号。
如果没有发现明显问题，请明确说明，并指出尚未验证的部分。
```

在 Pi 中执行 `/reload`，然后输入：

```text
/sub:reviewer 检查 src/auth 中的认证代码。
```

将 `src/auth` 替换为你项目中的路径。审查助手会在独立的 Herdr 标签页中启动，并将结果发回主对话。等待期间，你可以继续处理其他工作。

也可以直接让主 Pi 委派：

```text
让 reviewer 检查 src/auth 中的缺陷和测试遗漏。
```

## 日常使用

| 你想做什么 | 操作方式 |
| --- | --- |
| 查看可用角色或配置错误 | `/profiles` |
| 启动助手，或给它追加任务 | `/sub:reviewer <任务>` |
| 让 Pi 选择助手 | 告诉 Pi 将任务委派给合适的角色 |
| 查看进度 | 让 Pi 列出子助手，或打开助手的 Herdr 标签页 |
| 停止当前任务，但保留助手会话 | 让 Pi 中断该子助手 |
| 结束使用 | 让 Pi 关闭子助手，或手动关闭其 Herdr 标签页 |
| 清理已删除 Main 遗留的 Sub 会话和通信文件 | `/clean-sub` |

在同一个主会话（Main）中，多次调用 `/sub:reviewer` 会复用该角色已打开的子助手（Sub）。如果它正在工作，新任务会排队。任务完成后，标签页不会自动关闭。提示词要求 Sub 默认安静执行，仅通过 `talk` 交付完成结果、报告需要 Main 输入的阻塞、影响决策或协作的重要变化，以及明确要求的状态查询；不发送常规确认或逐步进度。Main 对无需行动的普通进度默认不回复、不向用户转述。这是提示词约束，不是消息过滤：每条已发送的 `talk` 仍会唤醒接收方或进入其待处理队列。必要的进度汇报后 Sub 默认继续工作；只有完成任务或需要等待 Main 回复时，才用 `endTurn: true` 显式结束本轮。

**Sub-agents（子助手）** 列表只显示当前 Main 创建的助手：**Open** 包含所有已打开的子助手，包括空闲或状态未知的；**Resumable** 包含已确认关闭、且保存文件仍存在的持久化会话。其他 Main 或分叉会话不会继承这些助手，也不能恢复它们。重载或恢复同一个 Main 则会保留关联。

如果想将角色应用到当前 Pi，而不是打开子助手，可以这样启动：

```bash
pi --profile reviewer
```

不传入 `--profile` 时，Pi 原有的工具、模型和技能配置保持不变。

## 自定义角色

### 配置放在哪里

- **个人配置：** `~/.pi/agent/subagent/profiles/<name>/`
- **项目配置：** 项目或其上级目录中的 `.pi/subagent/profiles/<name>/`，仅在项目信任后加载。

每个目录都需要一份 `config.json`，其中的 `name` 必须与目录名一致。距离当前工作目录更近的项目配置会替换上级目录或个人目录中的同名角色，不会合并字段。旧式的 `<name>.json` 单文件配置仍然受支持。

### 角色指令

将角色说明写在 `config.json` 旁边的 `instructions.md` 中。它优先于 JSON 内的 `"instructions": "..."` 字段；文件不存在时才使用 JSON 字段。角色指令会补充 Pi 原有的项目上下文，而不是替换它。

指令文件不能为空，且不能超过 65,536 个字符。文件无效或无法读取时会报错，不会静默忽略。

修改角色后执行 `/reload`。已经打开的子助手保留启动时的配置，需要关闭并重新打开才能使用新配置。

### 可选设置

按需在 `config.json` 中添加：

| 字段 | 作用 |
| --- | --- |
| `"invocation": "manual"` | 只允许用户通过 `/sub:reviewer` 等命令启动。默认值为 `"both"`，也允许 Pi 自行委派。 |
| `"sessionPersistence": "persistent"` | 保存子助手对话，关闭后可以恢复。默认值为 `"ephemeral"`，仅保存在内存中。 |
| `"model": "provider/model-id"` | 指定 Pi 配置中可用的模型。 |
| `"thinkingLevel": "high"` | 请求所选模型支持的思考级别。 |
| `"skills": ["skill-name", "./path/to/SKILL.md"]` | 加载已安装的技能，或使用相对于角色配置的路径。 |
| `"extensions": ["npm:pi-model-calibration", "./hooks.ts"]` | 为子助手显式加载额外扩展，包括不提供工具的提示词或事件插件。 |

通过 `/sub:reviewer` 启动的持久化助手，在关闭后，可以从同一个已保存的主会话中再次执行该命令来恢复。不同的主会话各自拥有独立的助手。设置为手动调用的角色不能由 Pi 自行委派。

### 子助手扩展白名单

在角色的 `config.json` 中添加，例如：

```json
"extensions": ["npm:pi-model-calibration"]
```

支持 Pi 的 npm、`git:`、HTTP(S) 仓库地址、`builtin:` 标识，以及本地扩展文件或包目录。本地相对路径以 **配置文件所在目录** 为基准，也支持绝对路径和 `~/`。本地路径不存在时，启动会报错；重复条目只加载一次。包来源交给子助手中的 Pi 解析，可能触发下载或安装，不会在主 Pi 读取角色配置时执行。

`npm:` / `git:` 条目使用 Pi 的临时包缓存，已全局安装的包不一定在该缓存中；离线使用时，可直接列出已安装的入口文件，例如 `"extensions": ["~/.pi/agent/npm/node_modules/pi-model-calibration/index.ts"]`，避免重新下载。

不配置或设置 `[]` 时，不额外加载插件。子助手仍使用 `--no-extensions`：只显式加载通信与 Herdr 集成、常规 MCP 支持、角色工具依赖的扩展，以及此白名单，不会自动继承主 Pi 的其他插件。项目角色仍须经过项目信任，同名角色覆盖时不会合并白名单。

这个字段只控制 **Sub 启动**，不会给使用 `pi --profile` 的当前进程动态加载扩展；该场景仍需使用 Pi 的 `-e` 或常规扩展配置。扩展的加载不会自动将其工具加入角色的 `tools`；自定义非 MCP 工具仍须在主 Pi 中可用。

扩展可以执行代码、读取上下文并修改提示词，**白名单不是沙箱**，只添加你信任的插件。修改后重载主 Pi，并关闭、重新打开相关子助手。对于 `model-calibration`，加载后还需其规则匹配子助手所选模型才会注入校准提示词。

### 角色专属技能

将技能放在角色目录中，就只会在选中该角色时加载，无需填写 `skills` 字段：

```text
reviewer/
├── config.json
├── instructions.md
└── skills/
    └── code-review/
        └── SKILL.md
```

### 主 Pi 的委派规则

在 `~/.pi/agent/subagent/MAIN.md` 或受信任项目的 `.pi/subagent/MAIN.md` 中写入规则，例如：

```markdown
宣布任务完成之前，让 reviewer 审查本次代码变更。
```

这些指令只适用于主 Pi，不会加载到子助手中。主 Pi 和子助手都需要遵守的项目规则应放在 `AGENTS.md` 中。

## 清理已删除会话的遗留文件

持久化 Sub 与普通会话一起使用 Pi 原生会话目录，ID 格式为 `sub-<UUID>`：

```text
~/.pi/agent/sessions/<工作目录编码>/<timestamp>_sub-<UUID>.jsonl
```

相同工作目录的 Sub 沿用 Main 的会话目录（包括 `--session-dir` 自定义目录）；指定其他工作目录时使用该目录对应的 Pi 常规存储。临时 Sub 仍使用 `--no-session`。原生 `/resume` 可以发现持久化 Sub；因此 `--continue` 也可能选中最近活动的 Sub。

归属信息双向保存在 JSONL 中：Main 的 `subagent-run` 自定义条目记录 Sub ID 和文件路径；Sub 的 `subagent-owner` 自定义条目记录自身 ID、Main ID 和 Main 文件路径。这些条目不进入模型上下文，重载或恢复时不会重复写入未变化的归属信息。

- `/clean-sub` 扫描 Pi 全局原生会话库及当前自定义会话目录，永久删除找不到所属 Main ID 的孤儿 Sub JSONL 文件，同时清理孤儿运行时通信目录。也会检查记录的 Main 文件路径，保护保存在扫描范围之外的 Main。
- 退出 Pi 时（`session_shutdown` 的 `reason` 为 `quit`）自动执行清理，但只清理会话头中工作目录与当前目录相同的 Sub。切换会话、fork 和重载不触发清理；判断 Main 是否存在仍跨项目检查，避免误删跨目录委派的 Sub。
- 始终保护当前会话或所属 Main，包括尚未保存的会话。缺失归属元数据的 Sub 会保留并警告；无法读取文件、会话头无效或归属冲突时，在删除前中止清理。不删除共享会话目录、普通会话、角色配置或设置。不新增独立索引，也不迁移旧存储。

清理前请关闭孤儿 Sub 标签页；清理只删除文件，不关闭运行中的助手。当前会话目录之外的其他自定义存储不会被扫描 Sub 文件，需要从相应存储运行 `/clean-sub`。

## 使用须知

助手间消息使用自定义收件卡片，由 Pi 原生处理启动准备，不再添加用户角色唤醒消息。详见[消息机制](docs/messaging.md)。

- **子助手依赖 Herdr。** 不支持无界面后台运行；最多同时打开四个子助手，子助手不能继续委派。
- **子助手不支持 fork 或 clone。** Sub 标签页中的 `/fork` 和 `/clone` 会被取消，不影响 Main 会话。
- **角色配置不是沙箱。** 子助手以你的系统用户身份运行，配置“只读角色”不等于限制文件系统权限。
- **MCP 沿用 Pi 的常规配置。** 角色只选择非 MCP 工具，不隔离或筛选 MCP 服务。自定义的非 MCP 工具必须来自主 Pi 已加载的扩展。
- **子助手拥有独立对话。** 它会收到任务、角色配置和常规项目上下文，但不会收到主对话的聊天记录。请在任务中提供必要信息。
- **重载主 Pi 不会关闭子助手。** 不再需要时请关闭标签页；异常崩溃后可能需要手动清理。

新建或恢复子助手时，插件会在已有的运行通信目录中创建权限为 `0600` 的私有 POSIX shell 启动脚本。终端只接收固定短命令 `sh "$PI_SUBAGENT_LAUNCH"`，脚本路径通过标签页环境变量传入，完整 Pi 参数从文件读取。不再使用 shell 探针，也不再向终端输入长行，因此即使 shell 仍在初始化，也不会触发 macOS 的 canonical 行输入长度限制。插件等待最多 60 秒，确认同一 pane 和 terminal 中检测到的 Pi 已进入空闲状态，再命名并提交任务。等待支持取消，启动失败会尝试关闭新建标签页。参见 [Herdr 已知问题 #4950](https://github.com/herdrdev/herdr/issues/4950)。

脚本在被 shell 打开后自行删除；Main 也会在 Pi 就绪或启动失败、超时、取消时兜底删除，即使标签页关闭失败也会尝试回收。每次新启动还会回收已超过 5 分钟、且创建进程确认不存在的残留启动脚本；仍存活的进程、存活状态不明的进程、符号链接、其他文件和通信目录不会被扫描清理逻辑删除。检查或删除遗留脚本失败时会输出警告并跳过，不会阻塞新启动或其他条目的回收。原有通信目录的生命周期保持不变，脚本回收不依赖操作系统定期清空临时目录。

如果找不到角色或启动失败，先运行 `/profiles`，检查目录名与 `name` 是否一致、项目是否受信任，以及引用的工具、技能和扩展是否可用。如果提示 Herdr 不可用，请确认 Pi 正在 Herdr 工作区内运行。

旧版 Herdr 如需隐藏或显示子助手，可安装可选的 [Herdr 配套插件](herdr-plugin/README.md)（英文说明）。新版 Herdr Desktop 使用原生父子列表，不需要此配套插件。

## 开发

```bash
npm install
npm run check
pi -e ./src/index.ts
```

维护者可参考[发布指南](docs/releasing.zh-CN.md)，了解首次 npm 发布、Trusted Publisher 配置和后续自动发布流程。
