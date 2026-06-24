# Matt Pocock Skills 使用说明

本文档整理自 `mattpocock/skills` 仓库，适合想把这套 Skills 用在 Claude Code、Codex 或类似 AI 编程助手中的用户。

仓库地址：

```text
https://github.com/mattpocock/skills
```

本地检查路径：

```text
/private/tmp/mattpocock-skills-inspect
```

## 1. 这套 Skills 是什么

这不是 Flutter 模板，也不是上传 GitHub 的工具。

它是一套给 AI 编程助手使用的工作流程说明。每个 `SKILL.md` 都是在告诉 AI：

- 什么情况下应该使用这个流程
- 应该先问什么、后做什么
- 如何产出 PRD、issue、测试、架构报告、交接文档等
- 如何避免 AI 直接乱写代码

简单理解：

```text
普通 AI 对话：你说一句，AI 做一步。
Skills 工作流：给 AI 一套明确流程，让它按工程方法推进。
```

## 2. 安装

### 2.1 前置条件

你需要本机能运行：

```bash
node -v
npm -v
```

如果没有 Node.js，需要先安装 Node.js。

### 2.2 安装仓库里的 Skills

在终端运行：

```bash
npx skills@latest add mattpocock/skills
```

安装时会让你选择：

- 要安装哪些 skills
- 安装到哪个 AI coding agent
- 是否安装 `/setup-matt-pocock-skills`

建议至少安装：

```text
ask-matt
setup-matt-pocock-skills
grill-with-docs
to-prd
to-issues
implement
tdd
diagnosing-bugs
handoff
```

### 2.3 在项目中初始化

进入你自己的代码项目目录后，先运行：

```text
/setup-matt-pocock-skills
```

它会帮你配置三类信息：

```text
1. issue tracker
   例如 GitHub Issues、GitLab Issues、本地 markdown issue

2. triage labels
   例如 needs-triage、needs-info、ready-for-agent、ready-for-human、wontfix

3. domain docs
   例如 CONTEXT.md 和 docs/adr/
```

这些配置会被后续的 `triage`、`to-prd`、`to-issues`、`implement` 等 skills 使用。

## 3. 目录结构说明

仓库核心目录是：

```text
skills/
```

里面分成几类：

```text
skills/engineering     工程开发相关
skills/productivity    通用效率流程
skills/misc            杂项工具
skills/personal        作者个人工作流
skills/in-progress     实验中
skills/deprecated      已废弃
```

重点看：

```text
skills/engineering/
skills/productivity/
```

## 4. 推荐主流程

### 4.1 从想法到上线

适合：你想开发一个新功能，但还没有完全想清楚。

推荐流程：

```text
/setup-matt-pocock-skills
  ↓
/grill-with-docs
  ↓
如果需要验证想法：/prototype
  ↓
/to-prd
  ↓
/to-issues
  ↓
新会话中逐个 issue 使用 /implement
  ↓
/review
```

示例：

```text
/grill-with-docs 我想给 Flutter App 增加会员订阅功能
```

然后 AI 会追问：

- 会员有哪些等级？
- 免费用户和付费用户权限怎么区分？
- 订阅失败怎么处理？
- 是否需要恢复购买？
- 哪些页面会受影响？

需求清楚后：

```text
/to-prd
```

再拆任务：

```text
/to-issues
```

最后实现其中一个 issue：

```text
/implement 根据 PRD 和 #12 实现会员状态展示
```

### 4.2 修 bug

适合：报错、测试失败、性能慢、行为不对。

推荐流程：

```text
/diagnosing-bugs
```

示例：

```text
/diagnosing-bugs 登录成功后偶尔不会跳转首页
```

AI 应该先建立可复现反馈循环，而不是直接猜代码。

### 4.3 管理一堆 issue

适合：开源项目或团队项目里积压了很多 bug report / feature request。

推荐流程：

```text
/triage
```

示例：

```text
/triage Show me anything that needs my attention
```

或：

```text
/triage Let's look at #42
```

## 5. User-invoked 和 Model-invoked

这个仓库里有两类 skill：

### User-invoked

你需要手动输入，比如：

```text
/to-prd
/handoff
/teach Flutter
```

这类 skill 通常有：

```yaml
disable-model-invocation: true
```

### Model-invoked

AI 可以根据上下文自动调用，也可以由你手动触发。

例如：

```text
tdd
diagnosing-bugs
domain-modeling
codebase-design
```

## 6. Engineering Skills

### 6.1 ask-matt

用途：

当你不知道应该用哪个 skill 或哪条流程时，用它做路由。

适合场景：

- 不确定该先写 PRD 还是先做原型
- 不知道 bug 应该走 `triage` 还是 `diagnosing-bugs`
- 想知道从想法到实现的完整路径

用法：

```text
/ask-matt 我有一个支付功能想做，但还没有想清楚流程
```

示例输出方向：

```text
先用 /grill-with-docs 澄清需求。
如果支付状态机不清楚，开新会话用 /prototype 验证。
清楚后用 /to-prd，再用 /to-issues 拆任务。
```

### 6.2 setup-matt-pocock-skills

用途：

第一次在某个仓库使用这套 skills 前，配置项目级信息。

适合场景：

- 刚安装完 mattpocock/skills
- 想让 AI 知道 issue 在哪里
- 想让 AI 知道 triage 标签怎么对应
- 想让 AI 知道 `CONTEXT.md` 和 ADR 放在哪里

用法：

```text
/setup-matt-pocock-skills
```

它会问你：

```text
issue tracker 用 GitHub、GitLab、local markdown 还是其他？
triage 标签用默认名还是自定义？
项目是单一 CONTEXT.md，还是 monorepo 多上下文？
```

### 6.3 grill-with-docs

用途：

在有代码仓库的情况下，开发前进行需求和设计追问，并同步沉淀项目文档。

适合场景：

- 新功能还没想清楚
- 需求边界模糊
- 领域术语混乱
- 想边讨论边更新 `CONTEXT.md` / ADR

用法：

```text
/grill-with-docs 我想增加订单取消功能
```

示例追问：

```text
取消发生在支付前还是支付后？
部分取消是否允许？
取消后库存如何恢复？
用户取消和管理员取消是否是同一个概念？
```

### 6.4 implement

用途：

根据 PRD 或 issue 实现具体代码。

适合场景：

- 已经有 PRD
- 已经有 ready-for-agent 的 issue
- 需要 AI 按现有约定实现一个明确任务

用法：

```text
/implement 实现 #24：用户可以在设置页切换深色模式
```

推荐输入：

```text
/implement 根据 docs/prd/dark-mode.md 和 issue #24 实现深色模式设置
```

它会尽量：

- 使用 `tdd`
- 定期跑类型检查
- 跑相关单测
- 最后跑完整测试
- 完成后使用 `review`
- 提交当前分支

### 6.5 to-prd

用途：

把当前对话整理成 PRD，并发布到 issue tracker。

适合场景：

- 需求已经聊清楚
- 想把聊天内容变成正式开发说明
- 后续要拆 issue 或交给 agent 开发

用法：

```text
/to-prd
```

示例：

你先和 AI 讨论：

```text
我要做会员订阅功能，免费用户只能看 3 篇文章，会员无限阅读。
```

聊清楚后运行：

```text
/to-prd
```

生成 PRD 包括：

```text
Problem Statement
Solution
User Stories
Implementation Decisions
Testing Decisions
Out of Scope
Further Notes
```

### 6.6 to-issues

用途：

把 PRD、spec 或计划拆成多个可独立开发的 issue。

适合场景：

- 一个功能太大，需要拆小
- 多个 agent 或多人并行开发
- 想把任务拆成端到端的 vertical slice

用法：

```text
/to-issues docs/prd/subscription.md
```

好的拆法：

```text
Issue 1：展示当前会员状态
Issue 2：完成订阅购买流程
Issue 3：处理订阅过期状态
Issue 4：添加恢复购买入口
```

不推荐拆法：

```text
Issue 1：改数据库
Issue 2：改 API
Issue 3：改 UI
```

因为每个 issue 应该尽量是可以单独验证的端到端切片。

### 6.7 triage

用途：

处理别人提交的 issue 或外部 PR，把它们变成可执行状态。

适合场景：

- 开源项目有人提交 bug report
- issue 描述不完整
- 有很多需求需要分类
- 想判断某个 issue 是否 ready for agent

用法：

```text
/triage Show me anything that needs my attention
```

查看指定 issue：

```text
/triage Let's look at #42
```

移动状态：

```text
/triage Move #42 to ready-for-agent
```

它会处理这些状态：

```text
needs-triage
needs-info
ready-for-agent
ready-for-human
wontfix
```

### 6.8 prototype

用途：

做一次性原型，用来回答某个设计问题。

适合场景：

- 状态机光靠讨论想不清楚
- UI 需要实际看几个版本
- 不确定交互体验是否成立
- 不想直接污染正式代码

用法：

```text
/prototype 我想验证购物车优惠券叠加规则
```

逻辑原型示例：

```text
/prototype 验证订单状态从 pending 到 paid、cancelled、refunded 的转换是否合理
```

UI 原型示例：

```text
/prototype 做 3 个不同版本的设置页布局让我切换比较
```

原则：

```text
原型是 throwaway code。
验证完要删除，或者把结论吸收到正式实现。
```

### 6.9 diagnosing-bugs

用途：

系统化诊断 bug 或性能问题。

适合场景：

- 用户说某功能坏了
- 测试失败
- 页面偶发崩溃
- 性能退化
- 错误原因不明显

用法：

```text
/diagnosing-bugs 搜索框输入中文时偶尔崩溃
```

它的流程：

```text
1. 建立反馈循环
2. 复现并最小化
3. 提出假设
4. 加日志或插桩验证
5. 修复并加回归测试
6. 清理调试代码并总结原因
```

### 6.10 tdd

用途：

用测试驱动开发实现功能或修 bug。

适合场景：

- 需求明确
- 可以写自动化测试
- 想避免 AI 直接写一大坨代码
- 修 bug 时需要防止回归

用法：

```text
/tdd 实现邮箱格式校验
```

或在其他 skill 中被调用：

```text
/implement 根据 issue #15 实现登录失败提示
```

`implement` 会在合适的位置使用 `tdd`。

基本循环：

```text
Red：先写失败测试
Green：写最少代码让测试通过
Refactor：重构但保持测试通过
```

### 6.11 domain-modeling

用途：

建立和维护项目的领域术语、关系和架构决策。

适合场景：

- “用户”和“客户”到底是不是一回事
- “订单取消”和“退款”边界不清楚
- 想把业务术语写入 `CONTEXT.md`
- 需要记录 ADR

用法：

```text
/domain-modeling 梳理一下课程、章节、课时之间的关系
```

示例输出方向：

```text
Course 包含多个 Section。
Section 包含多个 Lesson。
Lesson 是用户实际学习的最小单元。
```

### 6.12 codebase-design

用途：

分析和设计模块接口，让模块更深、更好测、更容易被 AI 理解。

适合场景：

- 模块接口太复杂
- 代码散在多个文件里，理解一个概念要跳来跳去
- 测试只能测内部细节
- 不知道 seam 应该放在哪里

用法：

```text
/codebase-design 帮我设计支付模块的接口
```

它关注：

```text
Module
Interface
Depth
Seam
Adapter
Leverage
Locality
```

### 6.13 improve-codebase-architecture

用途：

扫描代码库，找架构改进机会，并生成 HTML 报告。

适合场景：

- 项目开始变复杂
- AI 经常改错地方
- 模块越来越浅
- 想定期维护代码健康

用法：

```text
/improve-codebase-architecture
```

它会找：

```text
哪里理解一个概念需要跳很多文件
哪里接口几乎和实现一样复杂
哪里为了测试抽了很多浅函数
哪里模块边界泄露了内部细节
哪里很难通过当前接口测试
```

### 6.14 resolving-merge-conflicts

用途：

解决正在进行中的 git merge 或 rebase 冲突。

适合场景：

- `git merge` 后出现 conflict
- `git rebase` 后出现 conflict
- 不确定应该保留哪边改动

用法：

```text
/resolving-merge-conflicts
```

示例：

```text
/resolving-merge-conflicts 我在合并 feature/subscription 到 main 时冲突了
```

## 7. Productivity Skills

### 7.1 grill-me

用途：

没有代码仓库时，对计划或设计进行强力追问。

适合场景：

- 产品想法
- 商业计划
- 文章选题
- 课程设计
- 不依赖具体 repo 的技术方案

用法：

```text
/grill-me 我想做一个帮助 Flutter 新手排查错误的工具
```

它会一次只问一个问题，并给推荐答案。

### 7.2 grilling

用途：

通用追问流程，是 `grill-me` 和 `grill-with-docs` 背后的基础 skill。

适合场景：

- 你希望 AI 不要急着实现
- 先把设计树上的关键分支问清楚
- 每个问题都希望 AI 给推荐答案

用法：

```text
/grilling 帮我把这个课程大纲问清楚
```

通常你不需要直接用它，更多是由其他 skill 调用。

### 7.3 handoff

用途：

把当前对话整理成交接文档，让新会话或另一个 agent 接着干。

适合场景：

- 当前上下文太长
- 要从主需求讨论切到原型会话
- 想让另一个 AI 接手
- 想保留当前进展但重新开一个干净窗口

用法：

```text
/handoff 下一轮要继续实现订阅功能的购买流程
```

它会生成：

```text
当前目标
已确认决策
未解决问题
相关文件/issue/PRD
建议下一步使用哪些 skills
```

### 7.4 teach

用途：

把当前目录当作长期学习工作区，让 AI 持续教你一个主题。

适合场景：

- 学 Flutter
- 学 TypeScript
- 学 GitHub
- 学 AI Agent
- 学产品设计
- 学英语写作

用法：

```text
/teach 我想学 Flutter，从零做到能发布 App
```

它会维护：

```text
MISSION.md
RESOURCES.md
NOTES.md
lessons/*.html
reference/*.html
learning-records/*.md
assets/*
```

示例：

```text
/teach 我想学怎么写 Codex Skill
```

AI 可能会创建：

```text
lessons/0001-what-is-a-skill.html
reference/skill-file-structure.html
learning-records/0001-understood-skill-triggering.md
```

### 7.5 writing-great-skills

用途：

学习如何写好 AI skill。

适合场景：

- 想写自己的 `SKILL.md`
- 想优化已有 skill
- 想理解 user-invoked 和 model-invoked 的区别
- 想减少 skill 的重复、冗长和触发错误

用法：

```text
/writing-great-skills 帮我检查这个 SKILL.md 的结构
```

## 8. Misc Skills

### 8.1 git-guardrails-claude-code

用途：

给 Claude Code 配安全钩子，防止 AI 执行危险 git 命令。

适合场景：

- 担心 AI 自动 `git push`
- 担心 AI `git reset --hard`
- 担心 AI 删除未提交代码

用法：

```text
/git-guardrails-claude-code
```

会阻止类似命令：

```text
git push
git reset --hard
git clean -f
git branch -D
git checkout .
git restore .
```

### 8.2 setup-pre-commit

用途：

给 JS/TS 项目配置 pre-commit 检查。

适合场景：

- 提交前自动格式化
- 提交前跑类型检查
- 提交前跑测试
- 团队想统一提交质量

用法：

```text
/setup-pre-commit
```

它会配置：

```text
Husky
lint-staged
Prettier
typecheck
test
```

### 8.3 migrate-to-shoehorn

用途：

把 TypeScript 测试里的 `as` 类型断言迁移到 `@total-typescript/shoehorn`。

适合场景：

- 测试数据只需要部分字段
- 测试里有很多 `as Type`
- 测试里有 `as unknown as Type`

用法：

```text
/migrate-to-shoehorn
```

迁移前：

```ts
const user = {
  id: "1",
} as User;
```

迁移后：

```ts
const user = fromPartial<User>({
  id: "1",
});
```

### 8.4 scaffold-exercises

用途：

生成课程练习目录结构。

适合场景：

- 做课程
- 做练习题
- 给学生准备 problem / solution / explainer

用法：

```text
/scaffold-exercises 创建一个关于 Flutter 状态管理的练习章节
```

生成结构类似：

```text
exercises/
  01-state-management/
    01.01-introduction/
      explainer/
        readme.md
    01.02-counter-state/
      problem/
      solution/
```

## 9. Personal Skills

这些偏作者个人工作流，不一定适合所有人。

### 9.1 edit-article

用途：

编辑和改进文章草稿。

适合场景：

- 文章结构混乱
- 段落太长
- 论证顺序不清楚
- 想提升清晰度和流畅度

用法：

```text
/edit-article drafts/my-article.md
```

它会先按标题拆分文章，确认 section 顺序，再逐节重写。

### 9.2 obsidian-vault

用途：

管理 Obsidian 笔记库。

适合场景：

- 搜索笔记
- 创建新笔记
- 维护 index note
- 使用 `[[wikilinks]]` 连接知识

用法：

```text
/obsidian-vault 找一下和 RAG 相关的笔记
```

或：

```text
/obsidian-vault 创建一篇关于 Flutter Navigator 的笔记
```

## 10. In-progress Skills

这些还在实验中，可能不稳定。

### 10.1 review

用途：

审查某个固定点以来的改动。

适合场景：

- review 一个分支
- review 一个 PR
- review WIP 改动
- 检查是否符合 spec 和项目标准

用法：

```text
/review since main
```

或：

```text
/review since HEAD~5
```

它分两条线审查：

```text
Standards：是否符合项目代码规范
Spec：是否符合 issue / PRD / spec
```

### 10.2 decision-mapping

用途：

把模糊想法拆成一系列调查和决策任务。

适合场景：

- 不知道方案该怎么选
- 需要先调研再开发
- 问题太大，无法直接写 PRD

用法：

```text
/decision-mapping 我们要不要把状态管理从 Provider 换成 Riverpod
```

可能拆成：

```text
1. 调查当前 Provider 使用范围
2. 对比 Riverpod 迁移成本
3. 验证一个页面的迁移原型
4. 判断是否值得全量迁移
```

### 10.3 writing-fragments

用途：

写文章前收集碎片素材。

适合场景：

- 有很多零散想法
- 暂时不想整理结构
- 想先把观点、例子、句子都收集起来

用法：

```text
/writing-fragments 我想写一篇关于 AI 编程助手的文章
```

它会收集：

```text
观点
例子
金句
半成品想法
抱怨
场景
对话
```

### 10.4 writing-shape

用途：

把 markdown 原材料整理成可发布文章。

适合场景：

- 已经有一堆素材
- 需要结构化成文章
- 想逐段打磨
- 想讨论用列表、表格、引用还是段落

用法：

```text
/writing-shape drafts/raw-notes.md
```

它会边写边问：

```text
这一段对读者新增了什么？
如果删掉这一段会坏掉什么？
这里应该是 prose 还是 list？
开头承诺的东西是否还在推进？
```

### 10.5 writing-beats

用途：

把文章写成一个个叙事 beat。

适合场景：

- 想写故事型文章
- 想让文章像旅程一样展开
- 不想一次性生成全文

用法：

```text
/writing-beats drafts/fragments.md
```

它会：

```text
先让你选第一个 beat
只写一个 beat
然后给你几个下一步转向
你选一个，再继续
```

## 11. Deprecated Skills

这些已经废弃，保留是为了历史参考。一般不建议新项目使用。

### 11.1 design-an-interface

原用途：

让多个 sub-agent 设计完全不同的模块接口，然后比较。

适合旧场景：

```text
/design-an-interface 帮我设计支付模块 API
```

现在建议：

```text
/codebase-design
```

### 11.2 ubiquitous-language

原用途：

从对话中提取 DDD 术语表，保存为 `UBIQUITOUS_LANGUAGE.md`。

适合旧场景：

```text
/ubiquitous-language 梳理订单系统术语
```

现在建议：

```text
/domain-modeling
```

### 11.3 qa

原用途：

交互式 QA 会话，用户口述 bug，AI 帮忙创建 GitHub issue。

适合旧场景：

```text
/qa 我来报几个 App 里的问题
```

现在更建议：

```text
/triage
```

### 11.4 request-refactor-plan

原用途：

通过采访生成详细重构计划，并发布为 GitHub issue。

适合旧场景：

```text
/request-refactor-plan 我想重构认证模块
```

现在建议组合：

```text
/grill-with-docs
/to-prd
/to-issues
```

## 12. 常用组合示例

### 12.1 我要做一个新功能

```text
/grill-with-docs 我想增加会员订阅功能
/to-prd
/to-issues
/implement 根据 #12 实现会员状态展示
```

### 12.2 我要修一个复杂 bug

```text
/diagnosing-bugs 用户登录后偶尔停留在登录页
```

### 12.3 我要整理开源项目 issue

```text
/triage Show me anything that needs my attention
/triage Let's look at #42
```

### 12.4 我要让 AI 接手下一轮

```text
/handoff 下一轮继续实现会员订阅的购买流程
```

### 12.5 我要学习一个长期主题

```text
/teach 我想系统学习 Flutter
```

### 12.6 我要改善项目架构

```text
/improve-codebase-architecture
```

### 12.7 我要写自己的 skill

```text
/writing-great-skills 帮我设计一个用于 Flutter 调试的 SKILL.md
```

## 13. 推荐学习顺序

如果你刚开始，只需要先理解这几个：

```text
1. ask-matt
2. setup-matt-pocock-skills
3. grill-with-docs
4. to-prd
5. to-issues
6. implement
7. diagnosing-bugs
8. tdd
9. handoff
```

等熟悉后再看：

```text
triage
prototype
domain-modeling
codebase-design
improve-codebase-architecture
teach
writing-great-skills
```

## 14. 最简记忆版

```text
不知道用哪个：ask-matt
第一次配置：setup-matt-pocock-skills
开发前问清楚：grill-with-docs
整理需求文档：to-prd
拆开发任务：to-issues
动手实现：implement
修复杂 bug：diagnosing-bugs
测试驱动：tdd
上下文交接：handoff
长期学习：teach
架构体检：improve-codebase-architecture
```
