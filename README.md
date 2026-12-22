# Vibe Learning

> 问一句，AI 边讲边画一张图讲给你听。

Vibe Learning 是一个运行在本机浏览器里的可视化学习工具。你写下想学的东西，AI 会把答案拆成概念、关系、变化和规律，一边讲解，一边画成可以逐步展开的图。

这个仓库是基于 [Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning) 的增强版，主要修复了 Windows 与本地 Claude CLI 的兼容、分步图文字重叠，以及同一个页面只能按顺序提问的问题。它可以作为 Codex skill 使用，也兼容在 Claude Code 中运行。

![首页：写一句想学的](docs/images/home.png)

![一步步翻的图：每页出一个变化，讲它的话就画在旁边](docs/images/step.png)

![翻到最后，整张图连起来](docs/images/answer.png)

## 本增强版改了什么

- **支持并发问答**：第一个回答还在生成时可以继续提问；多个回答独立实时显示、互不覆盖，并且可以分别停止。最终记录按提问时间排序，不受回答完成顺序影响。
- **修复分步图文字重叠**：切换「下一步」时，上一步的说明会收起，只显示当前步骤，不再把多页文字叠在同一位置。
- **适配 Windows 与 Codex/DeepSeek 环境**：Windows 下会从 `claude.cmd` 找到真正的 CLI 可执行文件；作为 Codex skill 使用，并通过本地 `claude` 命令接入 Claude Code 或兼容的 DeepSeek 模型配置。
- **补齐回归验证**：加入并发问答、独立停止、顺序保存、步骤图切换和文字可见性的浏览器测试。

## 能做什么

- **每个回答一张 AI 自己画的图**。图上写真名字和术语，每个术语配一句大白话。有先后关系的内容会分页展开，像老师在白板上边讲边画。
- **多个问题同时进行**。新问题不必等旧问题结束；每个回答有自己的流式输出和停止按钮。
- **哪段没看懂，选中它接着问**。问答挂在侧边的备注里，备注还可以展开成一整页继续追问。
- **记着你一路是怎么问下来的**。左侧目录、顶部地图和重点标记会保留学习过程。
- **复述检查**。用自己的话讲一遍，AI 会把你讲的画出来，再与正确模型对比，帮你改正理解。
- **数据留在本机**。学习记录保存在 `~/.vibe-learning/`，提问使用本机 CLI 已配置的账号和额度。

## 环境要求

- Node.js 18 或更高版本。
- 本机已安装并登录 `claude` 命令。它可以是 Claude Code，也可以是通过 CLI 配置接入 DeepSeek 等后端的兼容环境。
- 一个现代浏览器。
- 核心页面可在 Windows、macOS 和 Linux 运行；原项目的自动图标、桌面快捷方式安装器仍然只支持 macOS。

## 安装

### 作为 Codex skill 使用

Windows PowerShell：

```powershell
git clone https://github.com/rubbi-hush/vibe-learning-skill "$env:USERPROFILE\.codex\skills\vibe-learning"
cd "$env:USERPROFILE\.codex\skills\vibe-learning"
node serve.mjs
```

macOS 或 Linux：

```bash
git clone https://github.com/rubbi-hush/vibe-learning-skill "$HOME/.codex/skills/vibe-learning"
cd "$HOME/.codex/skills/vibe-learning"
node serve.mjs
```

启动后在浏览器打开：

```text
http://127.0.0.1:4178/
```

Windows 下服务可以正常启动，但当前不会自动唤起浏览器，需要手动打开上面的地址。

### 作为 Claude Code skill 使用

把仓库放到 Claude Code 的 skills 目录，然后手动启动服务：

```bash
git clone https://github.com/rubbi-hush/vibe-learning-skill "$HOME/.claude/skills/vibe-learning"
node "$HOME/.claude/skills/vibe-learning/serve.mjs"
```

### 关于原版的 macOS 自动安装脚本

仓库里保留了原项目的 `install.sh` 和 `setup.mjs`，它们仍只支持 macOS，并且默认下载地址指向原作者仓库。要从这个增强版自动安装或更新，需要先把 `install.sh` 中的 `REPO` 改成你的 GitHub 仓库，再运行脚本。

## 使用

1. 在首页写一句想学的内容，按回车。
2. AI 会开始边讲边画；有先后关系的内容可以点「下一步」逐页查看。
3. 第一个问题还在回答时，可以直接继续输入第二个问题。
4. 每个回答底部都有单独的「停止」按钮；输入框旁的方形按钮可以停止全部回答。
5. 选中回答中的任意一段，可以继续追问；鼠标移到回答上，可以点复述图标检查自己是否真正理解。

## 启动、停止与调试

```text
node serve.mjs                 启动后台服务并打印首页地址
node serve.mjs run             前台运行，方便查看日志
node serve.mjs stop            停止服务
```

学习数据默认保存在：

```text
~/.vibe-learning/
```

可以用环境变量修改数据目录和端口：

```text
VIBE_LEARNING_HOME
VIBE_LEARNING_PORT
```

## 它怎么运转

```text
浏览器网页  ⇄  serve.mjs（127.0.0.1:4178）  ⇄  本机 claude CLI
                         │
                  ~/.vibe-learning/<项目>/：问答、资料
```

浏览器把问题发给本机服务，本机服务启动独立的 CLI 进程并流式回传。每个问题都有独立的任务状态，所以多个问题可以同时回答。回答格式和画图规则写在 `answer-spec.md`，项目结构和数据格式写在 `schema.md`。

AI 默认只能读取当前学习项目的文件夹，以及 `topic.json` 中 `sources` 声明的文件或网址；只能向项目的 `files/` 写入资料，不能运行系统命令。需要讨论电脑上的其他代码或文件时，可以在项目资料中添加路径，或按原版方式启用全局读取。

## 测试

浏览器回归测试需要一个真实学习项目目录，可用本机 Chrome，或通过 `CHROME` 环境变量指定 Edge、Chromium：

```text
node check.mjs <项目目录>
```

Windows PowerShell 示例：

```powershell
$env:CHROME = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
node check.mjs "$env:USERPROFILE\.vibe-learning\<项目目录>"
```

测试会检查并发问答、独立停止、提问顺序、所有图表类型、备注、复述、地图、步骤翻页和文字重叠等情况。

## 已知限制

- 自动安装图标和桌面快捷方式仍只支持 macOS。
- Windows 下需要手动访问 `http://127.0.0.1:4178/`。
- 回答质量和可用模型取决于本机 `claude` CLI 及其登录状态、网络环境和额度。
- 页面及默认回答规则以中文为主。

## 协议

本项目沿用 [MIT](LICENSE) 协议。页面使用的 marked、DOMPurify、KaTeX 及其协议保存在 [vendor/](vendor/README.md)。

原项目：[Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning)
