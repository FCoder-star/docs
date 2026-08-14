# Git Worktree 详解：并行开发、分支隔离与最终合并

## 1. 一句话理解

`git worktree` 的作用是：**让同一个 Git 仓库同时拥有多个独立的工作目录，每个目录可以 checkout 不同分支，从而并行开发。**

它不是用来替代分支的。  
它解决的是：**多个分支如何同时摆在硬盘上干活，而不用在同一个目录里反复 `git switch`。**

可以这样理解：

```text
分支 branch     = 一条代码演进线
worktree       = 某条代码线在硬盘上的一个独立工作目录
merge          = 分支和分支之间合并
```

## 2. 为什么需要 Worktree

如果只用普通分支，你通常只有一个项目目录：

```text
my-project/
```

你在这个目录里切换任务：

```bash
git switch feature/api
# 做 API 改动

git switch feature/ui
# 做 UI 改动
```

这会带来几个问题：

1. 当前改动没提交时，切分支可能失败。
2. 需要频繁 `stash`、`pop`，容易弄混。
3. IDE、终端、开发服务、构建缓存都绑定在同一个目录上，切分支会影响当前工作现场。
4. 多个 Codex、多个 IDE 或多个终端同时改同一个目录，容易互相覆盖。
5. 想同时跑两个版本做对比时，一个目录不够用。

使用 worktree 后，可以变成：

```text
my-project/                 main 或 A
my-project/.worktrees/api/  feature/api
my-project/.worktrees/ui/   feature/ui
my-project/.worktrees/test/ feature/test
```

每个目录都有自己的文件状态、暂存区、当前分支、构建输出和编辑现场。你不需要来回切分支，只需要进入对应目录工作。

## 3. Worktree 和 Branch 的核心区别

| 对比项 | Branch | Worktree |
| --- | --- | --- |
| 本质 | Git 提交历史中的一条开发线 | 硬盘上的一个独立工作目录 |
| 作用 | 保存某个方向的代码演进 | 让某个分支有独立文件夹可编辑 |
| 是否保存提交 | 是 | 否，提交仍然属于分支 |
| 是否能合并 | 能，分支之间合并 | 不能直接“合并 worktree 目录” |
| 解决的问题 | 代码版本分叉 | 多个分支同时工作 |
| 常见命令 | `git branch`、`git switch`、`git merge` | `git worktree add`、`git worktree list`、`git worktree remove` |

最重要的区别：

```text
合并的是 branch，不是 worktree。
worktree 只是 branch 的工作目录。
```

## 4. 一个重点限制：同一个分支不能出现在多个 Worktree 里

这是使用 worktree 时最容易踩坑的地方：

> **Git 不允许同一个分支同时被多个 worktree checkout。**

也就是说，下面这种想法是不成立的：

```text
worktree 1 -> 分支 A
worktree 2 -> 分支 A
worktree 3 -> 分支 A
```

如果你这样做，Git 会报类似错误：

```text
fatal: 'A' is already checked out at '...'
```

原因是：分支本质上是一个可移动引用。提交、重置、变基、合并都会改变这个引用。如果同一个分支同时被多个目录使用，Git 无法判断哪个目录才是这个分支当前状态的权威来源。

正确做法是：

```text
A 是起点
worktree 1 -> A-api
worktree 2 -> A-ui
worktree 3 -> A-test
```

也就是：

```text
从 A 分支派生多个独立分支，再为每个分支创建一个 worktree。
```

## 5. 标准创建方式

假设当前主线分支叫 `A`，你想并行做三件事：

1. API 改动
2. UI 改动
3. 测试补充

可以这样创建：

```bash
cd /path/to/my-project

git switch A
git pull --ff-only

mkdir -p .worktrees

git worktree add .worktrees/api -b A-api A
git worktree add .worktrees/ui -b A-ui A
git worktree add .worktrees/test -b A-test A
```

创建后结构类似：

```text
my-project/                 A
my-project/.worktrees/api/  A-api
my-project/.worktrees/ui/   A-ui
my-project/.worktrees/test/ A-test
```

然后分别进入不同目录工作：

```bash
cd .worktrees/api
# 修改 API 相关代码

cd ../ui
# 修改 UI 相关代码

cd ../test
# 修改测试相关代码
```

如果是配合 Codex CLI 并行开发，可以开多个终端：

```bash
codex -C .worktrees/api
codex -C .worktrees/ui
codex -C .worktrees/test
```

每个 Codex 会话只处理自己的目录和分支，互不污染。

## 6. `.worktrees/` 应该加入 `.gitignore`

如果你把 worktree 放在项目目录下，比如：

```text
my-project/.worktrees/api
```

建议在主项目的 `.gitignore` 中加入：

```gitignore
.worktrees/
```

否则 Git 可能把 `.worktrees/` 目录当成项目里的普通目录，导致状态混乱。

也可以把 worktree 放到项目外面，例如：

```bash
git worktree add ../my-project-api -b A-api A
```

这种方式不需要在项目 `.gitignore` 中忽略 worktree 目录。

## 7. 每个 Worktree 如何提交

每个 worktree 都应该在自己的分支上提交。

例如 API worktree：

```bash
cd /path/to/my-project/.worktrees/api

git status
git add .
git commit -m "feat: implement api changes"
```

UI worktree：

```bash
cd /path/to/my-project/.worktrees/ui

git status
git add .
git commit -m "feat: update ui"
```

测试 worktree：

```bash
cd /path/to/my-project/.worktrees/test

git status
git add .
git commit -m "test: add coverage"
```

提交完成后，这些提交已经进入同一个 Git 仓库的数据里。因为多个 worktree 共享同一套 Git 对象库，所以主目录不需要“复制文件回来”。

## 8. 最后如何合并到一起

最后合并时，回到目标分支所在目录。假设最终要合回 `A`：

```bash
cd /path/to/my-project

git switch A
git pull --ff-only
```

然后逐个合并并验证：

```bash
git merge --no-ff A-api
# 跑测试或手工检查

git merge --no-ff A-ui
# 跑测试或手工检查

git merge --no-ff A-test
# 跑测试或手工检查
```

合并完成后，`A` 分支就包含了三个 worktree 的成果：

```text
A = 原来的 A + A-api 的提交 + A-ui 的提交 + A-test 的提交
```

这里要注意：

```text
git pull 是从远程同步代码。
git merge 是合并本地分支成果。
```

所以多个 worktree 的结果不是靠 `git pull` 拉回来，而是靠 `git merge A-api`、`git merge A-ui`、`git merge A-test` 合进来。

## 9. 更稳的合并方式：先合到集成分支

如果三个 worktree 改动都比较大，建议不要直接合进 `A`，而是先建一个集成分支：

```bash
cd /path/to/my-project

git switch A
git pull --ff-only

git switch -c integration/A-parallel-work
```

然后在集成分支上合并：

```bash
git merge --no-ff A-api
git merge --no-ff A-ui
git merge --no-ff A-test
```

测试通过后，再合回 `A`：

```bash
git switch A
git merge --no-ff integration/A-parallel-work
```

这种方式的优点：

1. `A` 分支更安全。
2. 如果集成失败，可以直接丢弃集成分支。
3. 多个并行任务之间的冲突可以集中处理。
4. 适合多人协作或多个 Codex 并行修改。

## 10. 合并冲突怎么处理

如果执行：

```bash
git merge A-ui
```

出现冲突，Git 会暂停合并。处理步骤：

```bash
git status
```

查看冲突文件，然后打开文件处理冲突标记：

```text
<<<<<<< HEAD
当前分支内容
=======
被合并分支内容
>>>>>>> A-ui
```

处理完后：

```bash
git add <冲突文件>
git commit
```

如果想放弃这次合并：

```bash
git merge --abort
```

建议每合并一个分支就跑一次测试。这样如果出问题，你知道问题来自刚刚合并的那个分支。

## 11. 实际场景

### 场景一：多个 Codex 窗口并行干活

你希望一个项目上同时开三个 Codex：

```text
Codex 1 -> 修 API
Codex 2 -> 做 UI
Codex 3 -> 补测试
```

不要让它们都在同一个项目目录里改。推荐：

```bash
git worktree add .worktrees/api -b codex/api A
git worktree add .worktrees/ui -b codex/ui A
git worktree add .worktrees/test -b codex/test A
```

然后分别启动：

```bash
codex -C .worktrees/api
codex -C .worktrees/ui
codex -C .worktrees/test
```

每个 Codex 都只改自己的分支。最后回到 `A` 或集成分支逐个 merge。

### 场景二：一个目录修 bug，一个目录继续开发功能

你正在 `feature/payment` 上开发，突然线上有 bug 要修。普通做法需要 stash 或提交半成品。

worktree 做法：

```bash
git worktree add ../my-project-hotfix -b hotfix/login main
```

然后你可以在新目录修 bug，原来的功能开发现场不动。

### 场景三：同时跑两个版本做对比

例如你要比较旧实现和新实现：

```bash
git worktree add ../my-project-old old-version
git worktree add ../my-project-new new-version
```

两个目录可以各自启动服务：

```bash
cd ../my-project-old
npm run dev -- --port 3000

cd ../my-project-new
npm run dev -- --port 3001
```

这样可以同时打开两个版本对照测试。

### 场景四：大型重构拆成多个并行方向

比如一个重构包含：

1. 类型系统调整
2. API 层拆分
3. UI 适配
4. 测试补齐

可以拆成：

```text
refactor/types
refactor/api
refactor/ui
refactor/tests
```

每个方向一个 worktree。最后先合到 `integration/refactor`，验证通过后再进入主分支。

## 12. 常用命令速查

这一节按实际使用顺序整理。下面示例里：

```text
A              = 起点分支或目标分支
A-api          = 从 A 派生出来的任务分支
.worktrees/api = 新 worktree 目录
```

### 12.1 查看 Worktree

查看当前仓库下所有 worktree：

```bash
git worktree list
```

输出示例：

```text
/path/to/my-project                 abc1234 [A]
/path/to/my-project/.worktrees/api  def5678 [A-api]
```

查看更适合脚本解析的详细信息：

```bash
git worktree list --porcelain
```

查看当前目录所在分支：

```bash
git branch --show-current
```

查看当前目录是不是普通 checkout，还是 linked worktree：

```bash
git rev-parse --git-dir
git rev-parse --git-common-dir
```

如果两者路径不同，通常说明当前目录是 linked worktree。

### 12.2 创建 Worktree

最常用：基于 `A` 创建新分支 `A-api`，并把它 checkout 到 `.worktrees/api`：

```bash
git worktree add .worktrees/api -b A-api A
```

含义：

```text
新目录：.worktrees/api
新分支：A-api
起点：A
```

如果分支 `A-api` 已经存在，只是想给它创建一个 worktree：

```bash
git worktree add .worktrees/api A-api
```

基于远程分支创建新 worktree：

```bash
git fetch origin
git worktree add .worktrees/api -b A-api origin/A
```

基于某个 commit 创建临时查看目录，不创建分支：

```bash
git worktree add --detach .worktrees/check abc1234
```

这种 detached worktree 适合查看历史版本、临时测试，不适合长期开发。长期开发建议创建分支。

### 12.3 进入 Worktree 工作

进入 worktree：

```bash
cd .worktrees/api
```

确认当前分支：

```bash
git branch --show-current
```

查看改动：

```bash
git status
```

如果配合 Codex CLI，可以直接指定工作目录启动：

```bash
codex -C .worktrees/api
```

也可以先进入目录再启动：

```bash
cd .worktrees/api
codex
```

### 12.4 提交 Worktree 里的改动

在 worktree 自己的目录里提交：

```bash
cd .worktrees/api

git status
git add .
git commit -m "feat: implement api changes"
```

每个 worktree 都应该提交到自己的分支：

```text
.worktrees/api  -> A-api
.worktrees/ui   -> A-ui
.worktrees/test -> A-test
```

不要让多个任务都堆在同一个分支里，否则最后很难拆分和回退。

### 12.5 合并 Worktree 的成果

回到目标分支所在目录，例如主项目目录：

```bash
cd /path/to/my-project

git switch A
git pull --ff-only
```

逐个合并任务分支：

```bash
git merge --no-ff A-api
git merge --no-ff A-ui
git merge --no-ff A-test
```

如果想先合到集成分支：

```bash
git switch A
git pull --ff-only

git switch -c integration/A-parallel

git merge --no-ff A-api
git merge --no-ff A-ui
git merge --no-ff A-test
```

验证通过后再合回 `A`：

```bash
git switch A
git merge --no-ff integration/A-parallel
```

### 12.6 处理合并冲突

合并时报冲突后，先查看状态：

```bash
git status
```

处理冲突文件后：

```bash
git add <冲突文件>
git commit
```

如果决定放弃本次合并：

```bash
git merge --abort
```

建议每合并一个分支就运行一次测试，方便定位问题来源。

### 12.7 同步远程代码

同步目标分支：

```bash
git switch A
git pull --ff-only
```

如果任务分支需要跟上 `A` 的最新代码，可以在对应 worktree 中执行：

```bash
cd .worktrees/api

git fetch origin
git merge A
```

或者使用 rebase，让任务分支保持线性：

```bash
cd .worktrees/api

git fetch origin
git rebase A
```

团队协作中如果分支已经推到远程并被别人基于它开发，谨慎使用 rebase。

### 12.8 移动、锁定和解锁 Worktree

移动 worktree 目录：

```bash
git worktree move .worktrees/api .worktrees/backend-api
```

锁定 worktree，避免被自动清理：

```bash
git worktree lock .worktrees/api --reason "long running api refactor"
```

解锁 worktree：

```bash
git worktree unlock .worktrees/api
```

锁定适合长期任务、临时挂起任务或外接硬盘上的 worktree。

### 12.9 删除和清理 Worktree

删除 worktree：

```bash
git worktree remove .worktrees/api
```

如果目录里还有未提交改动，Git 会拒绝删除。确认不要这些改动后，可以强制删除：

```bash
git worktree remove --force .worktrees/api
```

清理已经不存在的 worktree 记录：

```bash
git worktree prune
```

删除已经合并的分支：

```bash
git branch -d A-api
```

强制删除未合并分支：

```bash
git branch -D A-api
```

强制删除前要确认分支内容真的不需要了。

### 12.10 常见报错处理

如果创建 worktree 时报错：

```text
fatal: 'A-api' is already checked out at '...'
```

说明 `A-api` 分支已经被另一个 worktree 使用。解决方式是换一个新分支名：

```bash
git worktree add .worktrees/api-v2 -b A-api-v2 A
```

或者先删除原来的 worktree：

```bash
git worktree remove .worktrees/api
git worktree add .worktrees/api A-api
```

如果手动删除了 worktree 目录，导致 Git 记录还在：

```bash
git worktree prune
```

如果 `.worktrees/` 显示在 `git status` 里，说明没有忽略它。添加到 `.gitignore`：

```gitignore
.worktrees/
```

## 13. 推荐工作流

### 创建阶段

```bash
git switch A
git pull --ff-only

mkdir -p .worktrees

git worktree add .worktrees/task1 -b A-task1 A
git worktree add .worktrees/task2 -b A-task2 A
git worktree add .worktrees/task3 -b A-task3 A
```

### 开发阶段

```bash
cd .worktrees/task1
# 修改代码
git add .
git commit -m "feat: task1"

cd ../task2
# 修改代码
git add .
git commit -m "feat: task2"

cd ../task3
# 修改代码
git add .
git commit -m "feat: task3"
```

### 集成阶段

```bash
cd /path/to/my-project

git switch A
git pull --ff-only

git switch -c integration/A-tasks

git merge --no-ff A-task1
git merge --no-ff A-task2
git merge --no-ff A-task3
```

### 验证阶段

根据项目类型执行：

```bash
npm test
# 或
pnpm test
# 或
pytest
# 或
go test ./...
# 或
flutter test
```

### 合回目标分支

```bash
git switch A
git merge --no-ff integration/A-tasks
```

### 清理阶段

```bash
git worktree remove .worktrees/task1
git worktree remove .worktrees/task2
git worktree remove .worktrees/task3

git branch -d A-task1
git branch -d A-task2
git branch -d A-task3
git branch -d integration/A-tasks
```

## 14. 常见误区

### 误区一：以为 worktree 可以替代分支

不可以。worktree 只是工作目录，提交和合并仍然依赖分支。

### 误区二：以为多个 worktree 可以共用一个分支

不可以。同一个分支不能同时 checkout 到多个 worktree。

### 误区三：以为回主目录执行 `git pull` 就能拿到 worktree 的代码

不准确。`git pull` 是从远程同步代码。  
worktree 的成果要先提交到各自分支，然后通过 `git merge 分支名` 合并。

### 误区四：忘记复制本地配置

新 worktree 通常只有 Git 跟踪的文件。`.env`、`node_modules`、`venv`、本地密钥等被忽略文件不会自动出现。

可以手动复制：

```bash
cp .env .worktrees/api/.env
```

依赖也可能需要重新安装：

```bash
cd .worktrees/api
npm install
```

### 误区五：把 `.worktrees/` 提交进仓库

如果 `.worktrees/` 在项目目录内，一定要忽略：

```gitignore
.worktrees/
```

## 15. Worktree 的核心价值总结

worktree 的核心价值不是“让 Git 多一种合并方式”，而是：

```text
让多个开发现场同时存在。
```

它特别适合：

1. 多个 Codex 窗口并行开发。
2. 多个 IDE 窗口同时处理不同任务。
3. 一个任务做到一半时临时修 bug。
4. 同时运行两个版本做对比。
5. 大型重构拆成多个独立方向推进。
6. 不想频繁 stash 和切分支。

最终心智模型：

```text
branch 解决代码历史如何分叉。
worktree 解决多个分支如何同时工作。
merge 解决多个分支如何合并成果。
```

如果你只做一个任务，普通分支就够了。  
如果你要并行做多个任务，尤其是多个 Codex 或多个 IDE 同时工作，worktree 会明显降低互相干扰和上下文切换成本。
