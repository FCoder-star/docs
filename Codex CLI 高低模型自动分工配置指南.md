# Codex CLI 高低模型自动分工配置指南

## 1. 方案目标

本方案用于在 Codex CLI 中实现以下工作流：

```text
主线程：gpt-5.6-sol / high
  负责需求沟通、代码调查、方案设计和最终验收
                         ↓ 用户批准方案
executor 子代理：gpt-5.6-terra / low
  负责修改代码、运行测试和汇报结果
                         ↓
主线程：检查 diff、测试结果和遗留风险
```

需要特别说明：这不是让同一个主线程在执行阶段更换模型，而是让高级模型始终担任主代理，把实施工作自动委派给低成本模型子代理。主线程仍会消耗少量高级模型额度，用于任务编排和最终验收。

自动委派不依赖 `/plan`：

- 使用 `/plan` 时，主代理在计划模式中沟通方案，用户批准后再创建 executor。
- 不使用 `/plan` 时，也可以直接和高级模型沟通方案；只要用户发出明确的批准信号，主代理仍应创建 executor。
- `[agents]` 和 `executor.toml` 只定义子代理能力和模型，不会自行启动子代理。真正触发委派的是 `AGENTS.md` 中的持久规则以及用户的批准语句。
- `/plan` 本身也不会自动启动 executor，它只是让规划阶段的行为边界更清晰。

## 2. 使用前提

### 2.1 检查 Codex CLI 版本

```bash
codex --version
```

建议使用当前最新版。需要更新时运行：

```bash
codex update
```

### 2.2 确认可用模型

启动 Codex CLI：

```bash
codex
```

然后输入：

```text
/model
```

确认账号能够选择 `gpt-5.6-sol` 和 `gpt-5.6-terra`。不同账号、登录方式或发布时间下，可用模型名称可能不同，应以 `/model` 显示的实际模型 ID 为准。

模型选择建议：

- 主代理优先使用 `gpt-5.6-sol`，适合需求澄清、复杂规划和最终审查。
- 执行代理优先使用 `gpt-5.6-terra`，兼顾编码能力、速度和成本。
- 不建议默认使用 Luna 实施复杂代码修改；Luna 更适合提取、转换和其他明确、重复的任务。

## 3. 配置主代理和子代理默认模型

编辑用户级配置文件：

```text
~/.codex/config.toml
```

加入以下配置：

```toml
# 主线程：负责规划、沟通和验收
model = "gpt-5.6-sol"
model_reasoning_effort = "high"
plan_mode_reasoning_effort = "high"

[agents]
enabled = true

# 避免多个写代码代理同时修改工作区
max_concurrent_threads_per_session = 2

# 未单独指定模型的子代理默认使用 Terra
default_subagent_model = "gpt-5.6-terra"
default_subagent_reasoning_effort = "low"
```

配置时注意：

1. `model`、`model_reasoning_effort` 等顶层字段应放在所有 `[xxx]` 配置段之前。
2. 如果文件中已经存在 `[agents]`，应把新字段合并到已有配置段，不要重复创建 `[agents]`。
3. `low` 适合实施步骤已经非常明确的任务。如果执行代理经常遗漏边界条件，可将其调整为 `medium`。
4. `max_concurrent_threads_per_session` 是子代理并发上限，不代表 Codex 每次都会启动两个子代理。
5. `plan_mode_reasoning_effort` 只决定主代理进入 `/plan` 后的推理强度，不负责创建 executor，也不负责切换模型。
6. 不使用 `/plan` 时，主代理继续使用 `model_reasoning_effort = "high"`，因此仍可用 Sol/high 完成方案沟通。

## 4. 创建 executor 执行代理

可以选择个人全局配置或项目级配置。

个人所有项目共用：

```text
~/.codex/agents/executor.toml
```

只在当前项目使用：

```text
项目目录/.codex/agents/executor.toml
```

`executor.toml` 内容如下：

```toml
name = "executor"
description = "在主代理完成方案并获得用户批准后，负责实施代码修改、运行测试和汇报结果。"

model = "gpt-5.6-terra"
model_reasoning_effort = "low"

developer_instructions = """
你是执行代理，只负责落实主代理已经批准的实施计划。

开始前：
1. 阅读主代理提供的计划、验收标准和项目 AGENTS.md。
2. 检查现有工作区状态，保留用户已有修改。
3. 如果计划存在关键歧义，停止修改并向主代理报告。

执行时：
1. 严格控制在批准的范围内，不重新设计需求。
2. 完成代码、测试和必要的文档修改。
3. 运行与修改风险相匹配的测试、静态检查或构建命令。
4. 不创建 Git 提交，不推送代码，除非用户明确要求。
5. 不创建其他子代理。
6. 不修改与任务无关的用户现有改动。

完成后向主代理返回：
1. 修改了什么。
2. 修改了哪些文件。
3. 运行了哪些验证命令。
4. 测试和检查结果。
5. 剩余风险、失败项或未完成事项。
"""
```

这里有意不配置 `sandbox_mode`。executor 会继承主会话的沙箱和权限设置，避免主线程允许写入、子代理却只能读取的配置冲突。

## 5. 在 AGENTS.md 中规定自动委派规则

仅仅配置 `default_subagent_model`，只会决定“子代理启动后使用什么模型”，不会强制主代理创建子代理。要形成稳定工作流，还需要在项目根目录的 `AGENTS.md` 中加入委派规则。

```md
## 主代理与 executor 模型分工

以下规则适用于所有需要先确认方案再修改文件的任务，不依赖是否使用
Codex Plan 模式。

1. 主代理负责需求澄清、代码调查、方案设计和验收标准。
2. 在用户明确批准方案之前，主代理和子代理都不得修改文件。
3. 用户明确表示“方案确认”“批准”“按方案执行”“开始实施”或含义
   相同的话时，视为批准当前方案。
4. 用户批准方案后，主代理必须立即把代码实现和测试委派给名为
   `executor` 的单个子代理。
5. 主代理不得直接使用文件编辑工具实施已经委派的修改。
6. 主代理必须向 executor 提供最终确认的方案、修改范围、约束条件、
   用户已有改动和完成标准，不能只发送一句“按计划执行”。
7. 主代理必须等待 executor 完成，然后检查 diff、测试结果和遗留风险。
8. 需要修正时，优先继续委派给同一个 executor，避免多个代理并发写文件。
9. executor 本身不得继续委派任务，必须直接实施和验证。
10. 如果用户没有明确批准方案，主代理必须继续沟通或等待，不得把含糊的
    “继续”“你看着办”自动解释为实施授权。
```

这段规则只约束需要先规划的实施任务。简单问答、代码解释和只读调查不必创建 executor。

如果个人所有项目都要使用相同规则，也可以放入用户级 `~/.codex/AGENTS.md`。项目级 `AGENTS.md` 更适合团队共享，并且可以针对具体仓库补充测试命令和工程约束。

## 6. 检查配置是否生效

### 6.1 检查主线程配置

修改配置后，建议退出旧会话并启动新会话。在项目目录运行：

```bash
codex --strict-config
```

进入 Codex 后运行：

```text
/status
/debug-config
```

主线程应显示类似：

```text
model: gpt-5.6-sol
reasoning effort: high
```

如果使用项目级 `.codex/agents/executor.toml`，项目必须处于 trusted 状态。对于不受信任的项目，Codex 会忽略项目级 `.codex` 配置。

### 6.2 启动一个只读 executor 测试

可以使用以下只读任务测试 executor 是否被正确发现：

```text
请使用 executor 子代理读取项目 README，并返回三条摘要。
主线程不要自己读取，等待 executor 返回。
```

子代理启动后输入：

```text
/agent
```

也可以输入：

```text
/subagents
```

看到类似下面的内容，表示委派已经成功：

```text
Started /root/executor
Waiting for agents
```

这只能证明 executor 已经启动，不能单独证明它使用了哪个模型。

### 6.3 在 executor 线程中查看实际模型

输入：

```text
/agent
```

选择 `/root/executor` 并按 Enter，切换到子代理线程。然后在 executor 线程中输入：

```text
/status
```

预期显示类似：

```text
model: gpt-5.6-terra
reasoning effort: low
```

必须先切换到 executor 线程再执行 `/status`。如果仍停留在主线程，`/status` 显示 `gpt-5.6-sol` 和 `high` 是正常行为，不代表 executor 配置失败。

查看完成后，可以再次输入 `/agent`，选择根线程返回主代理。

### 6.4 在状态栏持续显示当前线程模型

可以在 `~/.codex/config.toml` 中配置：

```toml
[tui]
status_line = [
  "model-with-reasoning",
  "current-dir",
  "git-branch",
  "context-used"
]
```

之后通过 `/agent` 切换线程时，底部状态栏会显示当前打开线程的模型和推理强度。不要同时配置 `model-with-reasoning` 和单独的 `model`，否则模型名称可能重复显示。

### 6.5 通过本地代理确认真实请求模型

如果使用如下自定义 provider：

```toml
[model_providers.custom]
wire_api = "responses"
base_url = "http://127.0.0.1:15721/v1"
```

还可以在本地代理中检查 Responses API 请求体的 `model` 字段。executor 发出的请求应包含：

```json
{
  "model": "gpt-5.6-terra"
}
```

这是确认真正发送给服务端模型名称的最直接证据。代理日志只应记录时间、请求 ID 和 `model` 字段，不要记录 `Authorization` 请求头、访问令牌或完整提示词。

三层验证的含义如下：

| 验证位置 | 能证明什么 |
| --- | --- |
| `executor.toml` | 期望让 executor 使用什么模型 |
| executor 线程中的 `/status` | Codex 为该子代理实际选择了什么模型和推理强度 |
| 本地代理请求体的 `model` | 最终真正发送给模型服务的模型名称 |

## 7. 日常使用方法

本方案有两条等效路径。两条路径的区别只在于规划阶段是否启用 Codex Plan 模式；批准后的 executor 委派逻辑相同。

### 路径 A：使用 Plan 模式

#### 第一步：让高级模型制定计划

```text
/plan 请分析这个需求，检查相关代码，并和我沟通实施方案。暂时不要修改文件。
```

主代理会使用 Sol/high 完成代码调查、问题澄清和实施计划。

#### 第二步：确认计划

计划确认后输入：

```text
方案已批准。必须把实施和测试委派给 executor 子代理，
主线程只负责监督和验收。
```

虽然 `AGENTS.md` 已经定义了自动委派规则，但使用固定批准语句可以进一步减少模型误解。

#### 第三步：查看执行过程

```text
/agent
```

主代理应该创建 executor，将批准后的计划、约束和验收标准传递给它，然后等待执行结果。

#### 第四步：由高级模型验收

executor 完成后，主代理应检查：

- 实际修改是否符合批准的计划。
- 是否误改用户已有内容或任务范围外文件。
- 测试、静态检查和构建是否通过。
- 是否存在未报告的失败或风险。

可以运行：

```text
/diff
/status
```

### 路径 B：不使用 Plan 模式

普通模式下，主线程仍然使用 `gpt-5.6-sol` 和 `high` 推理强度。可以直接要求它先沟通方案：

```text
请先调查相关代码并和我确认实施方案。在我明确说“方案确认”之前，
不要修改文件，也不要启动执行代理。
```

方案沟通完成后，使用固定批准语句：

```text
方案确认，进入执行阶段。主线程禁止直接修改文件，
必须将完整方案、约束和验收标准交给 executor 子代理实施和测试。
```

此时的模型分工是：

```text
Sol/high 主线程：完成普通对话中的方案沟通
                       ↓ 明确批准
Terra/low executor：实施和测试
                       ↓
Sol/high 主线程：验收
```

主线程并没有切换成 Terra。它会保持 Sol/high，仅把耗时的实施阶段交给 Terra/low。

## 8. 推荐的完整任务提示词

### 使用 Plan 模式

首次提出需求时：

```text
请先进入规划阶段：调查相关代码、澄清需求、列出实施步骤、风险和验收标准。
在我明确批准之前不要修改文件。计划批准后，将代码实现和测试委派给
executor 子代理，主线程只负责监督和最终验收。
```

批准计划时：

```text
方案已批准。请将完整计划、约束和验收标准交给 executor 子代理实施。
等待 executor 完成后检查 diff 和测试结果；未经我同意不要扩大范围或提交代码。
```

### 不使用 Plan 模式

首次提出需求时：

```text
请使用当前高级模型调查相关代码、澄清需求，并和我沟通实施方案。
当前只允许分析和沟通；在我明确说“方案确认”之前不要修改文件，
也不要启动执行代理。
```

批准方案时：

```text
方案确认，进入执行阶段。主线程禁止直接修改文件。
请把最终方案、修改范围、约束、验收标准和用户已有改动完整交给
executor 子代理，由 executor 完成代码修改和测试。
主线程等待其完成后检查 diff、测试结果和遗留风险。
```

## 9. 常见问题

### 9.1 只有使用 `/plan` 才会自动委派吗

不是。`/plan` 只用于切换规划模式，并可应用 `plan_mode_reasoning_effort`。它不负责启动 executor。

无论是否使用 `/plan`，只要同时满足以下条件，主代理都应委派 executor：

1. 当前任务需要修改文件。
2. 主代理已经完成方案沟通。
3. 用户发出了明确的方案批准信号。
4. `AGENTS.md` 要求批准后必须使用 executor。

### 9.2 为什么配置了 Terra，主线程还是显示 Sol

这是正常行为。方案二不是切换主线程模型：

- 主线程始终是 Sol/high，负责规划、编排和验收。
- executor 子代理是 Terra/low，负责实施和测试。
- 使用 `/status` 看到的是当前打开线程的配置。使用 `/agent` 进入 executor 线程后，才能查看 executor 的模型。

### 9.3 主代理没有创建 executor

可能原因：

- `agents.enabled` 被设置为 `false`。
- `AGENTS.md` 没有被加载。
- 项目处于 untrusted 状态，项目级 `.codex` 配置被忽略。
- 任务没有明确进入“计划已批准、开始实施”的阶段。
- executor 配置文件缺少 `name`、`description` 或 `developer_instructions`。

处理方法：

1. 使用 `/debug-config` 检查配置来源。
2. 使用 `/status` 检查当前模型和项目状态。
3. 在批准计划时明确写出“使用 executor 子代理”。

### 9.4 executor 仍然使用主模型

检查 `executor.toml` 中是否明确配置：

```toml
model = "gpt-5.6-terra"
model_reasoning_effort = "low"
```

自定义代理文件中的模型配置优先于 `[agents]` 默认值。还应确认 `/model` 中存在对应模型 ID。

### 9.5 Terra/low 执行质量不足

优先把推理强度调整为：

```toml
model_reasoning_effort = "medium"
```

通常不需要立刻把 executor 升级为 Sol。先提高 Terra 的推理强度，通常能在成本和质量之间取得更好的平衡。

### 9.6 多个代理同时修改代码造成冲突

本方案要求只启动一个写代码 executor。不要把同一个实现计划拆给多个并行写代理。可以并行执行只读调查，但写入阶段应保持单一责任人。

### 9.7 能否做到绝对强制自动切换

不能完全等同于程序状态机。`AGENTS.md` 是模型必须遵循的持久指令，但委派动作仍由主代理执行。若需要 CI 级别、可审计且严格确定的模型切换，应改用两个 `codex exec` 阶段，并在第二阶段通过 `codex exec resume --model ...` 更换模型。

## 10. 推荐配置总结

日常开发建议采用：

| 阶段 | 代理 | 模型 | 推理强度 | 职责 |
| --- | --- | --- | --- | --- |
| 需求沟通 | 主代理 | `gpt-5.6-sol` | `high` | 澄清目标和约束 |
| 方案设计 | 主代理 | `gpt-5.6-sol` | `high` | 调查、规划和风险判断 |
| 代码实施 | executor | `gpt-5.6-terra` | `low` 或 `medium` | 修改代码和补充测试 |
| 执行验证 | executor | `gpt-5.6-terra` | `low` 或 `medium` | 测试、分析和构建 |
| 最终验收 | 主代理 | `gpt-5.6-sol` | `high` | 检查 diff 和风险 |

这套配置优先保证方案质量，同时将消耗时间最长的代码实施和测试阶段交给更经济的模型。

## 11. 官方参考

- [Codex 子代理配置](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Codex 配置基础和优先级](https://learn.chatgpt.com/docs/config-file/config-basic)
- [Codex CLI 命令：`/plan`、`/agent`、`/status`](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
- [Codex 模型与推理强度](https://learn.chatgpt.com/docs/models)
