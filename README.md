# 食方 AI Skills 合集

[![submodule](https://img.shields.io/badge/repo-git%20submodules-blue)](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

食方（Shifang）AI 产品线 SDK 对接技能文档合集。每个子目录是一个独立的 Git 仓库，通过 **git submodule** 统一管理。

> **主仓库：** https://github.com/yuht-a/sf-skills.git

---

## 技能总览

| 技能 | 平台 | 产品线 | GitHub 仓库 |
|------|------|--------|-------------|
| AI秤 SDK | Windows | AI秤 | [sf-windows-skill-aiscale](https://github.com/yuht-a/sf-windows-skill-aiscale) |
| AI秤 SDK | Android | AI秤 | [sf-android-skill-aiscale](https://github.com/yuht-a/sf-android-skill-aiscale) |
| 社餐插件 SDK | Windows | 社餐 | [sf-windows-skill-aidish](https://github.com/yuht-a/sf-windows-skill-aidish) |
| 社餐插件 SDK | Android | 社餐 | [sf-android-skill-aidish](https://github.com/yuht-a/sf-android-skill-aidish) |
| 烘焙插件 SDK | Windows | 烘焙 | [sf-windows-skill-aibaking](https://github.com/yuht-a/sf-windows-skill-aibaking) |
| 烘焙插件 SDK | Android | 烘焙 | [sf-android-skill-aibaking](https://github.com/yuht-a/sf-android-skill-aibaking) |

---

## 各技能详细概述

### 1. sf-windows-skill-aiscale — 食方AI秤 Windows SDK

**仓库：** https://github.com/yuht-a/sf-windows-skill-aiscale

食方AI秤 Windows 内置算法 SDK 对接文档。收银软件通过 **TCP Socket（端口 5566）** 或 **HTTP（端口 5567）** 与 AI 秤服务（SFScalePlugin.exe）通信，实现商品识别、反馈学习、电子秤重量触发自动识别、学习数据导入导出、局域网同步、基础库匹配、防损功能等。

- **通信方式：** TCP Socket（`FEEE_{JSON}_EEEF` 帧格式）/ HTTP REST
- **核心命令：** 28+ 个 cmd（100~231），涵盖初始化、识别、确认、激活、标定、学习、导出、防损等
- **自动触发：** 端口 5533 监听电子秤重量变化，自动触发识别
- **Demo 语言：** C#、JavaScript（Node.js/Electron）、Delphi
- **电子秤对接：** 串口读取 + OS2 协议

---

### 2. sf-android-skill-aiscale — 食方AI秤 Android SDK

**仓库：** https://github.com/yuht-a/sf-android-skill-aiscale

食方AI秤 Android 本地离线算法 SDK 对接文档。与 Windows 版不同，Android SDK 是**内置算法库**（AAR），直接在设备上运行 AI 识别，无需启动外部服务进程。收银 App 通过 `SFAiFreshManager` 单例调用识别、学习、标定等功能。

- **通信方式：** 本地 SDK 调用（无网络通信）
- **核心 API：** `SFAiFreshManager` 单例 — setAppAuth / checkLicense / activeDevice / init / recognize / feedback / setCropPoints / exportProductFeatureDB / importProductFeatureDB 等
- **AAR 依赖：** sf-ai-fresh-sdk-android.aar、sf-android-core、sf-android-dependence-scale、sf-opencv、sf-android-camera（可选）
- **相机模块：** SFCameraServicePreviewView / SFCameraPointCropView（可选，可用自己的相机）
- **NDK 架构：** armeabi-v7a
- **Demo 语言：** Java

---

### 3. sf-windows-skill-aidish — 食方AI社餐插件 Windows SDK

**仓库：** https://github.com/yuht-a/sf-windows-skill-aidish

食方AI社餐插件 Windows 版对接文档。插件通过 AI 摄像头自动识别菜品，收银员点击确认后推送识别结果。收银软件通过 **WebSocket（端口 6588）** 或 **HTTP（端口 6567）** 与插件通信。支持两种嵌入模式：悬浮窗口和子窗口嵌入（SetParent）。

- **通信方式：** WebSocket（推荐）/ HTTP REST
- **核心命令：** cmd=100（同步菜品）、cmd=200（识别结果推送）、cmd=300（显隐控制）
- **嵌入模式：** 悬浮模式 + 子窗口嵌入模式（SetParent）
- **临时菜方案：** code 匹配临时菜编码 → 用插件 price；普通菜 → 用收银软件自己的 price
- **Demo 语言：** C#、JavaScript、HTTP（C#）

---

### 4. sf-android-skill-aidish — 食方AI社餐插件 Android SDK

**仓库：** https://github.com/yuht-a/sf-android-skill-aidish

食方AI社餐插件 Android 版对接文档。命令集与 Windows 版相同，但 **Android 不支持子窗口嵌入（SetParent）**，只有悬浮模式。额外提供**数据预加载服务**，当插件异常退出（崩溃/被杀）时，收银 App 可绑定预加载服务保持数据热备，下次显示插件时快速恢复。

- **通信方式：** WebSocket（推荐）/ HTTP REST（与 Windows 相同端口）
- **核心命令：** cmd=100/101/110/111/120/121/200/300（与 Windows 相同）
- **Android 特有：** 数据预加载服务（`com.shifang.food.plugin.action.DATA_PRELOAD_SERVICE`）
- **插件包名：** `com.shifang.food.plugin`
- **AndroidManifest：** 需配置 `<queries>` 兼容 Android 11+ 包可见性
- **崩溃恢复：** WebSocket 断连 → 绑定预加载服务 → 拉起插件进程
- **Demo 语言：** Java

---

### 5. sf-windows-skill-aibaking — 食方AI烘焙插件 Windows SDK

**仓库：** https://github.com/yuht-a/sf-windows-skill-aibaking

食方AI社餐/烘焙插件 Windows 版对接文档。在社餐插件基础上扩展了烘焙场景（面包、小碗菜、早餐、分格餐盘、餐具识别等），支持场景模型切换和视频流推送。命令集更丰富（20 个 cmd），包含高级功能如学习、强化反馈、碗内菜品计数、识别状态控制等。

- **通信方式：** WebSocket（推荐）/ HTTP REST
- **核心命令：** 20 个 cmd（1/2/11/12/100~121/200~230/300~302）
- **高级功能：** cmd=201（识别明细）、cmd=210/211（学习/强化反馈）、cmd=220（碗内计数）、cmd=230（识别状态控制）、cmd=302（位置大小设置）
- **场景模型：** bowl（小碗菜）、breakfast（早餐）、dividedPlate（分格餐盘）、bread（烘焙）
- **嵌入模式：** 悬浮模式 + 子窗口嵌入模式
- **Demo 语言：** C#、JavaScript

---

### 6. sf-android-skill-aibaking — 食方AI烘焙插件 Android SDK

**仓库：** https://github.com/yuht-a/sf-android-skill-aibaking

食方AI烘焙插件 Android 版对接文档。在社餐 Android 插件基础上扩展烘焙场景。与 Windows 烘焙版命令集相同，但无子窗口嵌入模式，增加数据预加载服务。

- **通信方式：** WebSocket（推荐）/ HTTP REST
- **核心命令：** 与 Windows 烘焙版相同（20 个 cmd）
- **Android 特有：** 数据预加载服务（插件崩溃恢复）
- **场景模型：** bowl / breakfast / dividedPlate / bread
- **Demo 语言：** Java

---

## 产品线对比

### AI秤 vs 社餐插件 vs 烘焙插件

| | AI秤 | 社餐插件 | 烘焙插件 |
|---|---|---|---|
| **识别对象** | 水果、蔬菜、散装零食 | 菜品（堂食/自选） | 面包、小碗菜、早餐、分格餐盘 |
| **Windows 通信** | TCP Socket :5566 | WebSocket :6588 | WebSocket :6588 |
| **Android 通信** | 本地 SDK（AAR） | WebSocket :6588 | WebSocket :6588 |
| **识别触发** | 电子秤重量变化 | 收银员点击确认 | 收银员点击确认 |
| **反馈学习** | confirm() | 无 | cmd=210/211 |
| **场景模型** | 无 | 无 | bowl/breakfast/dividedPlate/bread |

### Windows vs Android 差异

| | Windows | Android |
|---|---|---|
| **AI秤** | TCP Socket + 外部进程 | 本地 AAR SDK |
| **社餐/烘焙插件** | WebSocket + 子窗口嵌入 | WebSocket + 悬浮模式 + 预加载服务 |
| **子窗口嵌入** | ✅ SetParent | ❌ 不支持 |
| **预加载服务** | ❌ | ✅ 插件崩溃恢复 |
| **Demo 语言** | C# / JS / Delphi | Java |

---

## Git Submodule 组织方式

本仓库（`sf-skills`）作为主仓库，每个技能子目录是独立的 Git 仓库，通过 **git submodule** 关联。

### 目录结构

```
sf-skills/                           ← 主仓库 (https://github.com/yuht-a/sf-skills.git)
├── README.md                        ← 本文件
├── sf-windows-skill-aiscale/        ← submodule
├── sf-android-skill-aiscale/        ← submodule
├── sf-windows-skill-aidish/         ← submodule
├── sf-android-skill-aidish/         ← submodule
├── sf-windows-skill-aibaking/       ← submodule
└── sf-android-skill-aibaking/       ← submodule
```

### 初始化主仓库

```bash
# 1. 创建主仓库
mkdir sf-skills && cd sf-skills
git init
git remote add origin https://github.com/yuht-a/sf-skills.git

# 2. 添加各子模块
git submodule add https://github.com/yuht-a/sf-windows-skill-aiscale.git
git submodule add https://github.com/yuht-a/sf-android-skill-aiscale.git
git submodule add https://github.com/yuht-a/sf-windows-skill-aidish.git
git submodule add https://github.com/yuht-a/sf-android-skill-aidish.git
git submodule add https://github.com/yuht-a/sf-windows-skill-aibaking.git
git submodule add https://github.com/yuht-a/sf-android-skill-aibaking.git

# 3. 提交
git add .
git commit -m "初始化主仓库，添加6个技能子模块"
git push -u origin main
```

### 克隆主仓库（含子模块）

```bash
# 方式一：克隆时自动初始化子模块
git clone --recurse-submodules https://github.com/yuht-a/sf-skills.git

# 方式二：已克隆后补充拉取子模块
git clone https://github.com/yuht-a/sf-skills.git
cd sf-skills
git submodule init
git submodule update
```

### 更新子模块到最新

```bash
# 拉取所有子模块的最新提交
git submodule update --remote

# 拉取指定子模块
git submodule update --remote sf-windows-skill-aiscale

# 提交子模块版本更新
git add sf-windows-skill-aiscale
git commit -m "更新 sf-windows-skill-aiscale 到最新版本"
```

### 子模块独立操作

```bash
# 进入子模块目录，像普通 Git 仓库一样操作
cd sf-windows-skill-aiscale
git pull origin main
git log --oneline -5

# 子模块内提交后，回到主仓库更新引用
cd ..
git add sf-windows-skill-aiscale
git commit -m "更新 sf-windows-skill-aiscale 引用"
```

### .gitmodules 文件

执行 `git submodule add` 后会自动生成 `.gitmodules` 文件，内容类似：

```ini
[submodule "sf-windows-skill-aiscale"]
    path = sf-windows-skill-aiscale
    url = https://github.com/yuht-a/sf-windows-skill-aiscale.git
[submodule "sf-android-skill-aiscale"]
    path = sf-android-skill-aiscale
    url = https://github.com/yuht-a/sf-android-skill-aiscale.git
[submodule "sf-windows-skill-aidish"]
    path = sf-windows-skill-aidish
    url = https://github.com/yuht-a/sf-windows-skill-aidish.git
[submodule "sf-android-skill-aidish"]
    path = sf-android-skill-aidish
    url = https://github.com/yuht-a/sf-android-skill-aidish.git
[submodule "sf-windows-skill-aibaking"]
    path = sf-windows-skill-aibaking
    url = https://github.com/yuht-a/sf-windows-skill-aibaking.git
[submodule "sf-android-skill-aibaking"]
    path = sf-android-skill-aibaking
    url = https://github.com/yuht-a/sf-android-skill-aibaking.git
```

---

## 许可证

所有子模块均采用 [木兰宽松许可证 v2（Mulan PSL v2）](http://license.coscl.org.cn/MulanPSL2) 开源。
