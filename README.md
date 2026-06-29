
> 📋 文档元信息
> - 基于大纲版本：v1
> - 原文来源：ArchGenAI · Codex完全指南，零基础入门看这一篇就够了
> - 最后更新：2026-06-25

---

# Codex 桌面端使用说明文档

本文档系统介绍 OpenAI Codex 桌面端的产品定位、安装配置、核心功能及进阶用法，面向首次接触 Codex 的用户。

<img width="1380" height="752" alt="Clipboard_Screenshot_1782735708" src="https://github.com/user-attachments/assets/c35f61e4-7e41-48af-9ea1-65d515440bf9" />


---

## 第一章：产品概述

### 1.1 产品定义

Codex 桌面端是 OpenAI 推出的独立桌面应用，定位为**多 AI Agent 协同管理平台**。其核心功能不是代码编辑，而是**任务分配、进度监控和结果审批**——用户可同时向多个 AI Agent 分派任务，各 Agent 独立执行，完成后统一汇报。

### 1.2 与 ChatGPT 的区别

Codex 与 ChatGPT 的核心差异在于定位：

- **ChatGPT** 是对话式 AI 助手，以问答交互为主要形式
- **Codex** 是 Agent 任务执行平台，具备项目管理、多任务并行、权限沙箱等专项能力

Codex 提供三种使用方式：

<img width="2880" height="1624" alt="Clipboard_Screenshot_1782735731" src="https://github.com/user-attachments/assets/2de80fd2-1739-4ff4-a249-bcb0e4c2413a" />


### 1.3 桌面端与 CLI 的关系

Codex CLI 与桌面端共享同一套引擎、配置和账号体系。桌面端提供图形化操作界面，CLI 通过终端命令行交互，操作效果一致。配置文件统一存放在 `~/.codex/` 目录下（Windows 路径为 `C:\Users\用户名\.codex\`）。

### 1.4 桌面端的核心能力

桌面端是 Codex 功能最完整的形态，提供以下六项核心能力：

<img width="1372" height="768" alt="Clipboard_Screenshot_1782735742" src="https://github.com/user-attachments/assets/7c039f90-1c39-4bff-8a93-09cae7526d17" />


---

## 第二章：安装与初始配置

### 2.1 下载与安装

1. 访问 [codex.openai.com](https://codex.openai.com/)，下载对应平台版本
2. 将 Codex 拖入应用程序文件夹（macOS）或运行安装包（Windows）
3. 启动应用

### 2.2 账号登录

1. 点击 **Sign in**
2. 跳转至浏览器，使用 ChatGPT 账号登录（支持 Google、Apple 登录）
3. 授权后自动返回桌面端

### 2.3 订阅方案

Codex 桌面端可免费下载，但正常使用需要 ChatGPT 付费订阅：

| 方案 | 价格 | 适用场景 |
|------|------|---------|
| Free | 免费 | 体验基础功能 |
| Plus | $20/月 | 个人日常使用（推荐） |
| Pro | $100/月 | 重度使用 |

**订阅方式**：通过 iOS App Store 订阅（使用外区 Apple ID），订阅绑定 ChatGPT 账号，登录 Codex 后自动生效。

土区 Apple ID 注册教程：[https://zhuanlan.zhihu.com/p/636440503](https://zhuanlan.zhihu.com/p/636440503)

**API Key 接入**：如果不使用 ChatGPT 订阅，Codex 支持通过 API Key 接入模型，可对接 OpenAI 官方 API（按量付费），或通过 cc-switch 接入第三方模型（如 DeepSeek）。

### 2.4 模型选择与推理程度

桌面端底部工具栏的模型选择器提供三个模型：

![图像](https://pbs.twimg.com/media/HLklKEQWMAA6MuF?format=jpg&name=large)

- **GPT-5.4**：日常任务推荐
- **GPT-5.5**：复杂问题处理
- **GPT-5.4-Mini**：简单任务（节省额度）

**推理程度**设置控制 AI 的思考深度，共四档可选。推理程度越高，回答质量越好，但速度更慢、额度消耗更大。

### 2.5 多账号管理与第三方模型接入：cc-switch

当需要轮换多个 ChatGPT 账号额度或接入国产模型（如 DeepSeek）时，可使用 cc-switch 工具。

[CC Switch GitHub 仓库地址](https://github.com/farion1231/cc-switch)

![图像](https://pbs.twimg.com/media/HLklbQDWkAA1-yk?format=jpg&name=large)

📌 **DeepSeek 接入教程**：[CC Switch 官方攻略合集](https://ccswitch.io/zh/tutorials/codex-deepseek-routing-guide)

### 2.6 首次权限设置（macOS）

macOS 用户首次启动后需授予两项权限：

**辅助功能（Accessibility）**
- 路径：系统设置 → 隐私与安全性 → 辅助功能 → 找到 Codex → 开启
- 用途：允许 Codex 操控桌面应用（点击按钮、输入文字等）
- 影响：不开则 Computer Use 功能不可用

**屏幕录制（Screen Recording）**
- 路径：系统设置 → 隐私与安全性 → 屏幕录制 → 找到 Codex → 开启
- 用途：允许 Codex 读取屏幕画面
- 影响：不开则 Computer Use 看不到界面

两项权限均服务于 Computer Use 功能，可后续按需开启。

---

## 第三章：界面与核心概念

### 3.1 主界面布局

![[Pasted image 20260625210934.png]]

- **侧边栏**（左侧）：所有项目和任务列表，点击切换
- **对话区域**（右侧）：选中 Thread 后显示与 AI 的对话内容
- **输入框**（底部）：向 AI 分派任务
- **工具栏**（顶部）：切换模型、打开浏览器、触发 Computer Use

### 3.2 核心概念：Project 与 Thread

**Project**：对应本地一个文件夹。用户指定文件夹后，Codex 读取其中文件作为 AI 上下文。可创建多个 Project 管理不同项目。

**Thread**：一次具体的任务会话。每个 Thread 拥有独立的上下文，Thread A 中的对话不会自动传递到 Thread B。

一个 Project 下可同时运行多个 Thread（如 Thread 1 修改样式、Thread 2 新增功能、Thread 3 运行测试），各 Agent 并行执行，互不干扰。这是桌面端的核心能力。


### 3.3 创建第一个项目

1. 点击侧边栏左上角的 **+** 或 **New Project**
2. 选择项目文件夹（建议选择具体项目目录，避免选整个文档目录以免扫描过多文件）
3. Codex 自动扫描文件结构作为 AI 上下文

### 3.4 第一个任务示例：生成网页

在 Project 下点击 **New Thread**，输入需求：

> 创建一个个人介绍页面。要求：标题为"Jacky无限生长"、自我介绍为"内容负责人+AI博主"、深色背景配白色文字、输出为独立 HTML 文件

Agent 将依次执行：读取文件 → 编写代码 → 运行命令。整个过程透明可见，需要确认的操作会弹出审批提示，审核后点击 Approve。

### 3.5 内置浏览器预览

在 Codex 侧边栏可预览生成的页面效果。

![[Pasted image 20260625205915.png]]

### 3.6 页面标注修改

如需修改页面内容，可直接在预览界面上标注：

1. 点击浏览器工具栏标注图标（或快捷键 `Cmd+.`）
2. 框选需修改的区域
3. 在输入框中描述修改要求（如"字号改大一倍，加粗"）
4. 按回车

Agent 收到标注后自动修改代码，刷新浏览器即可看到新效果。

### 3.7 多任务并行

在同一个 Project 下点击 **New Thread** 即可创建新任务，避免在原有 Thread 中继续对话导致上下文过长。侧边栏显示每个 Thread 的状态（running / completed / awaiting approval）。

### 3.8 审批模式

Codex 提供三档审批模式，在输入框左下角切换：

- **请求批准**：最严格。编辑外部文件、访问互联网均需确认。适用于首次打开陌生项目
- **替我审批**（默认）：自动批准大部分操作，仅风险操作弹窗确认。推荐日常使用
- **完全访问权限**：不受限制访问互联网和本地文件，无需确认。熟悉项目后可使用

---

## 第四章：性能与额度管理

### 4.1 Fast Mode

工具栏中 Fast 按钮（闪电图标）可开启快速模式，响应速度提升约 1.5 倍，但额度消耗相应增加：

| 模型 | Fast Mode 额度消耗倍数 |
|------|---------------------|
| GPT-5.5 | 2.5 倍 |
| GPT-5.4 | 2 倍 |

适用场景：实时等待 AI 回复时开启；长任务或不紧急时关闭以节省额度。

### 4.2 额度管理

Plus 用户每日额度在开启 Fast Mode 或同时运行多个 Thread 时消耗较快。可使用 cc-switch 进行多账号轮换来管理额度分配。

### 4.3 配置文件位置

Codex 配置文件为 `~/.codex/config.toml`。桌面端的设置修改均写入此文件。

手动编辑示例：

> model = "gpt-5.4"

桌面端也可直接打开：设置 → Codex Settings → Open config.toml。

![图像](https://pbs.twimg.com/media/HLkmnf-bkAAab7j?format=jpg&name=large)

---

## 第五章：高级工作流

### 5.1 Worktree 隔离

当多个 Thread 同时修改同一批文件时，Worktree 机制确保各 Agent 在独立的代码副本上工作，互不影响。用户可在修改完成后决定是否合并回主分支。

![图像](https://pbs.twimg.com/media/HLkmxGdWQAAH3fo?format=jpg&name=large)

**启用 Worktree 的场景：**
- 同时开启多个 Thread 修改同一批文件
- 需要让 Agent 大胆尝试新方案（不满意可丢弃）
- 需要先审查改动再决定是否合并

**无需启用 Worktree 的场景：**
- 仅开启一个 Thread
- 任务仅限于读取和分析代码

### 5.2 Review 面板

Agent 工作过程中可随时打开 Review 面板查看文件改动，以 diff 形式展示（绿色为新增，红色为删除）。

![图像](https://pbs.twimg.com/media/HLkm196XgAAC-2t?format=jpg&name=large)

Review 面板支持切换显示范围（分支 / 提交版本 / 上轮对话）。可在 diff 的某一行上悬停并点击 **+** 按钮直接写评论，Agent 会根据行内评论进行修改。

### 5.3 Appshots：快捷截图

快速按两下 **Command 键**，Codex 自动截取当前窗口画面及文字内容，发送到当前 Thread。

应用示例：
- Figma 中查看设计稿 → 双击 Command → Agent 获取设计稿
- 浏览器看到报错页面 → 双击 Command → Agent 获取报错信息
- 终端中查看日志 → 双击 Command → Agent 获取完整日志

快捷键可在偏好设置中自定义。需要辅助功能和屏幕录制权限。

![图像](https://pbs.twimg.com/media/HLkpg2fWoAApjIV?format=jpg&name=large)

### 5.4 AGENTS.md 规则系统

AGENTS.md 文件用于配置 Agent 的行为指令和偏好，分为两级：

**全局 AGENTS.md**（`~/.codex/AGENTS.md`）：对所有项目生效，适用于通用约束：

```
## 基础行为
- 默认使用中文回答
- 回答简洁直接，避免重复
- 不可逆操作前需确认
- 不输出密钥、Token 等敏感凭证
```

![图像](https://pbs.twimg.com/media/HLkpoDKW8AAYZ0z?format=jpg&name=large)

**项目级 AGENTS.md**（项目根目录）：仅对当前项目生效，优先级高于全局，适用于项目专属规范：

```
## 工程规范
- 使用 TypeScript，不用 JavaScript
- 组件放置于 src/components/
- 样式使用 Tailwind CSS
- 提交信息使用中文
```

每次开启 Thread，Codex 先读取全局规则，再读取项目级规则。冲突时以项目级为准。

---

## 第六章：Agent 扩展能力

![图像](https://pbs.twimg.com/media/HLkxG1EW0AAr5vH?format=jpg&name=large)

![图像](https://pbs.twimg.com/media/HLkpyG_WkAAHnPq?format=jpg&name=large)

### 6.1 三种能力说明

| 能力 | 作用范围 | 工作方式 | 适用场景 |
|------|---------|---------|---------|
| **Computer Use** | 整个桌面 | 截屏 + 模拟键鼠 | 测试桌面应用、填写表单、复现 GUI Bug |
| **内置浏览器** | Codex 自带浏览器 | 打开网页、点击、输入、截图 | 预览前端页面、调试样式、localhost 测试 |
| **Chrome 扩展** | 用户真实 Chrome | 使用用户登录态操作网页 | 需要登录的后台系统、Notion、Figma |

### 6.2 选用指南

- **前端开发 / 页面预览**：使用内置浏览器
- **桌面应用测试**：使用 Computer Use
- **已登录的网站 / SaaS 工具操作**：使用 Chrome 扩展

大多数场景内置浏览器即可满足。Computer Use 和 Chrome 扩展按需启用。

---

## 第七章：自动化与远程控制

### 7.1 Automations 自动化任务

Automation 是定时或条件触发的任务。设置规则后，Codex 自动在指定时间开启 Thread 执行预定义任务。

**创建步骤：**

1. 侧边栏点击 **自动化任务**，选择"对话创建"或"手动创建"
2. 填写信息：名称、Project、Prompt（任务描述）、触发方式（执行时间）
3. 执行模式建议选择 Worktree（无人监管时更安全）

**示例：每日 AI 日报**

- 新建 Automation，名称为"每日AI日报"
- 选择对应 Project
- Prompt 描述任务（如：使用已安装的 skill 生成中文 AI 日报并写入指定 Obsidian 目录）
- 设为每天早上 8点执行


**注意事项**：自动化任务在本地执行，电脑关机或 Codex 关闭时不会触发。需保持电脑开机且 Codex 运行。


### 7.2 防休眠配置

电脑休眠会导致远程连接中断和 Agent 任务中止。以下三种防休眠方案可选：

**方案一：Codex 自带设置**
- 设置中开启"运行时防止休眠"选项
- 最简单的方式，推荐优先使用

![图像](https://pbs.twimg.com/media/HLkt3n6XYAAQj3p?format=jpg&name=large)

**方案二：Mac 终端 caffeinate**
- 打开终端，输入：`caffeinate -d -i -m -s`
- 按 `Control + C` 停止
- 限时运行（如 2 小时）：`caffeinate -d -i -m -s -t 7200`

**方案三：Amphetamine（推荐）**
- Mac App Store 免费应用
- 菜单栏一键开启，支持按时间、应用、下载任务自动触发
- 可设置为"Codex 运行时保持唤醒"

![图像](https://pbs.twimg.com/media/HLktxdxaEAAn5nD?format=jpg&name=large)

**Windows 用户**：在电源设置中将"屏幕关闭时间"和"睡眠时间"设为"从不"。使用 Computer Use 时不能锁屏。

---

## 第八章：进阶功能

### 8.1 Memories：偏好记忆

Memories 功能让 Agent 记住用户在不同 Thread 中的偏好和习惯，新 Thread 自动继承。

**开启方式：**
- 设置中启用 Memories
- 或在 `~/.codex/config.toml` 中添加：

```
[features]
memories = true
```

开启后可在对话中指示 Agent 记住特定偏好（如"以后所有组件都用函数式写法"），后续 Thread 自动遵守。

### 8.2 Skills 插件商店

Codex 桌面端内置插件商店，目前已上架 100+ 插件，覆盖 Figma、Notion、GitHub、Gmail 等常用工具。

**插件与 Skill 的关系**：一个插件包含三部分——Skill、App 集成、MCP Server。Skill 可脱离插件独立存在，编写 SKILL.md 放入对应目录即可。建议先安装基础插件（文档、演示、视频），后续按需补充。

**cc-switch 统一管理 Skills**：cc-switch 可在 Codex、Claude Code 等 Agent 的 Skill 目录之间建立同步，一处安装多处可用。

**路由 Skill**：当工具的子 Skill 较多时（如飞书 CLI 可能有十几个子 Skill），可编写一个路由 Skill 自动根据任务类型选择合适的子 Skill。

### 8.3 视频生成

Codex 通过两个框架支持视频生成：

**HyperFrames**
- HeyGen 开源框架
- 工作流：描述画面 → Codex 编写 HTML + CSS + 动画 → 渲染为 MP4
- 优点：无需视频剪辑知识，HTML 是 AI 最擅长生成的格式

**Remotion**
- React + TypeScript 方案
- 控制更精细，需要一定前端基础

![图像](https://pbs.twimg.com/media/HLktfE-bkAAQwAo?format=jpg&name=large)

**示例 Prompt：**

> 生成一个 30 秒视频，展示三项核心数据：用户增长 200%、收入增长 3 倍、团队从 5 人扩至 20 人。深色背景，数据用大字体动画展示，每项数据停留 8 秒。

### 8.4 /goal 长期目标管理

对于跨度较大的任务（如"整个项目从 JavaScript 迁移到 TypeScript"），可使用 `/goal` 命令。

在对话中设定长期目标后，Codex 自动拆分为多个步骤。Goal 跨多个 Thread 存在，支持随时暂停、恢复、查看进度，直至目标完成。

---
